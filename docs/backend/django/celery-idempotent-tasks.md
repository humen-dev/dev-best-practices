# Make Celery tasks idempotent

**TL;DR:** assume every task can run more than once, and write it so a second run changes nothing:
upsert on a unique key instead of inserting, set values instead of incrementing, and guard
side effects with a conditional update. Then retries (`autoretry_for` + `retry_backoff`) and
`acks_late` become safe to turn on.

## Problem

A task runs again more often than it looks:

- a retry, manual or through `autoretry_for`, runs the whole task body again;
- with `acks_late`, a message whose worker died mid-task is delivered to another worker;
- on Redis, a message not acknowledged within the visibility timeout is delivered again;
- someone calls `.delay()` twice for the same event.

```python
@app.task(autoretry_for=(requests.ConnectionError,), retry_backoff=True)
def import_order(number):
    data = fetch_order(number)
    order = Order.objects.create(number=number, status=data["status"])
    for line in data["items"]:
        Item.objects.create(order=order, sku=line["sku"], quantity=line["quantity"],
                            price=line["price"])
        order.total += Decimal(line["price"]) * line["quantity"]
    order.save()
```

A second run fails on the unique `number` with `IntegrityError`. Without that constraint it would
create a second order with duplicate items. `total +=` doubles the total if the task runs again
on the same row.

## Solution

### 1. Give the data a unique key

```python
class Order(models.Model):
    number = models.CharField(max_length=32, unique=True)
    status = models.CharField(max_length=20)
    total = models.DecimalField(max_digits=12, decimal_places=2, default=0)
    confirmation_sent_at = models.DateTimeField(null=True, blank=True)


class Item(models.Model):
    order = models.ForeignKey(Order, on_delete=models.CASCADE, related_name="items")
    sku = models.CharField(max_length=64)
    quantity = models.PositiveIntegerField()
    price = models.DecimalField(max_digits=12, decimal_places=2)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["order", "sku"], name="unique_item_per_order"),
        ]
```

The database constraint is what makes "the same row" well defined. Without it,
two concurrent runs can both insert.

### 2. Upsert and set, never insert and increment

```python
from decimal import Decimal

import requests
from django.db import transaction


@app.task(
    autoretry_for=(requests.ConnectionError, requests.Timeout),
    retry_backoff=True,      # 1 s, 2 s, 4 s, ... randomised by retry_jitter (on by default)
    retry_backoff_max=600,   # cap one delay at 10 minutes (the default)
    max_retries=5,
    acks_late=True,
)
def import_order(number: str) -> None:
    data = fetch_order(number)  # network call outside the transaction

    with transaction.atomic():
        order, _ = Order.objects.update_or_create(
            number=number,
            defaults={"status": data["status"]},
        )
        Item.objects.bulk_create(
            [
                Item(order=order, sku=line["sku"], quantity=line["quantity"], price=line["price"])
                for line in data["items"]
            ],
            update_conflicts=True,
            unique_fields=["order", "sku"],
            update_fields=["quantity", "price"],
        )
        order.items.exclude(sku__in=[line["sku"] for line in data["items"]]).delete()
        order.total = sum(Decimal(line["price"]) * line["quantity"] for line in data["items"])
        order.save(update_fields=["total"])
```

Every statement writes the final state, so running the task twice leaves the same rows.
The transaction means a crash in the middle leaves nothing half-written for the next run.

### 3. Guard side effects with a conditional update

Email, webhooks and payment calls cannot be upserted. Claim the work with one atomic `UPDATE`,
and let only the run that wins do it:

```python
from django.utils import timezone


@app.task(acks_late=True)
def send_confirmation(order_id: int) -> None:
    claimed = Order.objects.filter(
        pk=order_id, confirmation_sent_at__isnull=True,
    ).update(confirmation_sent_at=timezone.now())
    if not claimed:
        return  # another run already sent it
    send_confirmation_email(order_id)
```

`update()` returns the number of rows changed, and the database lets only one concurrent
`UPDATE` match the `IS NULL` condition. If the API you call accepts an idempotency key,
pass a stable one (for example the order number) as well.

### 4. Send the task after the commit

```python
import_order.delay_on_commit(order.number)
```

A task sent inside `transaction.atomic()` can start before the commit and not find the row.
[`delay_on_commit()`](https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html#trigger-tasks-at-the-end-of-the-database-transaction)
(Celery 5.4+, `DjangoTask`) wraps the call in Django's
[`transaction.on_commit()`](https://docs.djangoproject.com/en/stable/topics/db/transactions/#django.db.transaction.on_commit).
Unlike `delay()`, it does not return the task id.

## Why it works

The Celery docs put it directly:
"[Ideally task functions should be idempotent](https://docs.celeryq.dev/en/stable/userguide/tasks.html)",
because the worker cannot tell whether a task is safe to run again.
By default Celery acknowledges a message just before running it, so a task that already started
never runs again: if the worker dies, the task is lost.
Retries and `acks_late` trade that loss for repeated runs, and repeated runs are harmless
only if the task is idempotent.

## Retry options

| Option | Default | What it does |
|--------|---------|--------------|
| [`autoretry_for`](https://docs.celeryq.dev/en/stable/userguide/tasks.html#Task.autoretry_for) | none | Exception classes that trigger an automatic `retry()`. |
| [`retry_backoff`](https://docs.celeryq.dev/en/stable/userguide/tasks.html#Task.retry_backoff) | `False` | `True`: delays of 1, 2, 4, 8 s... A number `n`: delays of `n`, `2n`, `4n`... seconds. |
| [`retry_backoff_max`](https://docs.celeryq.dev/en/stable/userguide/tasks.html#Task.retry_backoff_max) | `600` | Upper limit for one delay, in seconds. |
| [`retry_jitter`](https://docs.celeryq.dev/en/stable/userguide/tasks.html#Task.retry_jitter) | `True` | The computed delay becomes a maximum; the real delay is random between 0 and it. |
| `max_retries` | `3` | Then the task fails. `None` retries forever. |
| `dont_autoretry_for` | none | Exceptions excluded from `autoretry_for`. |

`autoretry_for` only helps with transient errors: timeouts, connection errors, HTTP 503.
A retried bug fails the same way five more times.

## Trade-offs

### When to acknowledge: `acks_late`

| Option | Pros | Cons |
|--------|------|------|
| Early ack (default) | A started task never runs twice. Safe for tasks that are not idempotent. | If the worker or machine dies mid-task, the task is lost. |
| [`acks_late=True`](https://docs.celeryq.dev/en/stable/userguide/configuration.html#std-setting-task_acks_late) | The message survives a worker or broker-connection failure and runs again. | The task can run twice, so it must be idempotent. Not a retry policy: a task that raises is still acknowledged, and so is one whose process is killed (see [`task_reject_on_worker_lost`](https://docs.celeryq.dev/en/stable/userguide/configuration.html#task-reject-on-worker-lost) and [`task_retry_on_worker_lost`](https://docs.celeryq.dev/en/stable/userguide/configuration.html#std-setting-task_retry_on_worker_lost)). |

The [FAQ](https://docs.celeryq.dev/en/stable/faq.html#should-i-use-retry-or-acks-late) sums it up:
use `retry` for Python errors, and add `acks_late` for idempotent tasks that must survive a worker failure.
The [optimizing guide](https://docs.celeryq.dev/en/stable/userguide/optimizing.html#prefetch-limits)
pairs `task_acks_late = True` with `worker_prefetch_multiplier = 1`, so a worker does not hold
messages it is not running yet.

### How to write: upsert vs insert

| Option | Pros | Cons |
|--------|------|------|
| `create()` / plain `bulk_create()` | Fastest. Obvious. | A second run duplicates rows or fails with `IntegrityError`. |
| [`get_or_create()` / `update_or_create()`](https://docs.djangoproject.com/en/stable/ref/models/querysets/#update-or-create) | One row at a time, readable. Calls `save()`, so signals fire. `create_defaults` sets values only on insert. | One or two queries per row. Without a unique constraint in the database, concurrent runs can insert duplicates. |
| [`bulk_create(update_conflicts=True, ...)`](https://docs.djangoproject.com/en/stable/ref/models/querysets/#bulk-create) | One `INSERT ... ON CONFLICT` statement for many rows; the database resolves races. | No `save()`, no `pre_save` / `post_save` signals. Not on Oracle. `unique_fields` is required on PostgreSQL and SQLite. Needs a unique constraint. |
| `bulk_create(ignore_conflicts=True)` | Skips rows that already exist. | Never updates them. Primary keys are not set. On MySQL and MariaDB it also turns some other errors into warnings. |

!!! tip "Recommendation"
    Make every task idempotent first: a unique constraint on the business key, `update_or_create`
    for single rows, `bulk_create(update_conflicts=True)` for batches, and a conditional `update()`
    in front of side effects. Then turn on `autoretry_for` for transient errors with
    `retry_backoff=True` and a finite `max_retries`. Add `acks_late=True` and
    `worker_prefetch_multiplier = 1` only for tasks where losing a run is worse than running twice.

## Pitfalls

!!! warning "Redis visibility timeout"
    On Redis, a message not acknowledged within the
    [visibility timeout](https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/redis.html#visibility-timeout)
    (1 hour by default) is delivered to another worker. With `acks_late`, a task that runs longer
    than that runs twice at the same time. A task with an `eta` or `countdown` further away than
    the timeout is delivered again and again. Set `broker_transport_options = {"visibility_timeout": ...}`
    above your longest task and longest countdown.

!!! warning "Do not autoretry `Exception`"
    It retries bugs and validation errors as well, and hides them for minutes behind the backoff.
    List the transient exceptions, and use `dont_autoretry_for` for subclasses that should fail at once.

!!! warning "Claim before or after the side effect"
    In `send_confirmation` above, the claim happens first: if sending fails, the email is never sent
    (at most once). Claim after sending and a crash in between sends it twice (at least once).
    Pick the failure you can live with.

!!! note "RabbitMQ quorum queues"
    On RabbitMQ 4.0 and later, quorum queues drop or dead-letter a message after 20 redeliveries,
    as the [`task_acks_late`](https://docs.celeryq.dev/en/stable/userguide/configuration.html#std-setting-task_acks_late)
    docs note. A task that keeps crashing its worker can disappear that way.
