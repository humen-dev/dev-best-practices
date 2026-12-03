# Choose a pagination style in DRF

**TL;DR:** `PageNumberPagination` when people need page numbers and a total on a table of modest size.
`CursorPagination` for large or fast-growing tables, infinite scroll and sync clients: it runs no
`COUNT(*)`, costs the same on page 1 and page 10,000, and does not skip or repeat rows when new ones
arrive. Avoid `LimitOffsetPagination` on large tables. Always cap the page size.

## Problem

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 50,
}
```

On a table with tens of millions of orders, every request to `/orders/?page=50000` runs two queries:

```sql
SELECT COUNT(*) FROM shop_order WHERE status = 'paid';
SELECT ... FROM shop_order WHERE status = 'paid'
ORDER BY created DESC LIMIT 50 OFFSET 2499950;
```

- The `COUNT(*)` runs on every page, not once. On PostgreSQL it
  [has to visit every matching row](https://wiki.postgresql.org/wiki/Slow_Counting) to check
  which ones the transaction can see, so its cost grows with the table.
- `OFFSET` reads and throws away all the rows before the page. Django's paginator docs warn that
  [high page numbers might be slow](https://docs.djangoproject.com/en/stable/ref/paginator/#django.core.paginator.Paginator.object_list).
- When a new order arrives between two requests, every row shifts by one: the client sees the last
  row of page 1 again at the top of page 2. A deleted row makes it skip one instead.

## Solution

Pagination is off by default: `DEFAULT_PAGINATION_CLASS` and `PAGE_SIZE` are both `None`,
and you [need both](https://www.django-rest-framework.org/api-guide/pagination/#setting-the-pagination-style).
Set a global default, and override it per view with `pagination_class`.

=== "PageNumberPagination"

    ```python
    from rest_framework.pagination import PageNumberPagination


    class OrderPagination(PageNumberPagination):
        page_size = 50
        page_size_query_param = "page_size"   # off by default
        max_page_size = 200
    ```

    Request: `/orders/?page=3`, or `?page=last`. Response:

    ```json
    {"count": 1023, "next": "...?page=4", "previous": "...?page=2", "results": [...]}
    ```

=== "LimitOffsetPagination"

    ```python
    from rest_framework.pagination import LimitOffsetPagination


    class OrderPagination(LimitOffsetPagination):
        default_limit = 50
        max_limit = 200   # None by default: ?limit=1000000 works
    ```

    Request: `/orders/?limit=50&offset=400`. Same response shape with `count`.

=== "CursorPagination"

    ```python
    from rest_framework.pagination import CursorPagination


    class OrderPagination(CursorPagination):
        page_size = 50
        ordering = ("-created", "-id")   # default: "-created"


    class Order(models.Model):
        created = models.DateTimeField(auto_now_add=True)
        ...

        class Meta:
            indexes = [models.Index(fields=["-created", "-id"], name="order_created_id_idx")]
    ```

    Request: `/orders/?cursor=cD0yMDI2LTExLTMw...`, an opaque value taken from `next` or `previous`.
    Response: `{"next": ..., "previous": ..., "results": [...]}`, no `count`. The query:

    ```sql
    SELECT ... FROM shop_order WHERE created < '2026-11-30T10:15:00+00:00'
    ORDER BY created DESC, id DESC LIMIT 51;
    ```

    One query, no `COUNT(*)`, no growing `OFFSET`. The extra row tells DRF whether a next page exists.

```python
class OrderViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Order.objects.order_by("-created", "-id")
    serializer_class = OrderSerializer
    pagination_class = OrderPagination   # None turns pagination off for this view
```

## Why it works

Page number and limit/offset pagination both go through a count and an `OFFSET`:
Django's [`Paginator.count`](https://docs.djangoproject.com/en/stable/ref/paginator/#django.core.paginator.Paginator.count)
calls `object_list.count()`, `LimitOffsetPagination` calls `queryset.count()` on every request,
and the page itself is a queryset slice, which Django turns into
[`LIMIT` and `OFFSET`](https://docs.djangoproject.com/en/stable/topics/db/queries/#limiting-querysets).

[Cursor pagination](https://www.django-rest-framework.org/api-guide/pagination/#cursorpagination)
(keyset pagination) remembers where the last page ended instead, and asks for rows after that
value with `WHERE created < ...`. With an index on the ordering field, the database jumps
straight to that point, so every page costs the same. Rows added before the cursor
do not move the rows after it.

## Trade-offs

| Option | Pros | Cons |
|--------|------|------|
| `PageNumberPagination` | Page numbers, a total, jump to any page, `?page=last`. Page links in the browsable API. | `COUNT(*)` on every request. Deep pages get slower. Inserts and deletes shift rows between pages. |
| `LimitOffsetPagination` | Client picks any offset and size; fits table widgets that work in offsets. | Same `COUNT(*)` and `OFFSET` costs. `max_limit` is `None` by default. |
| `CursorPagination` | No `COUNT(*)`. Constant cost per page with an index. Stable while rows are added. | No total, no page numbers, only next and previous. Needs an unchanging, (nearly) unique, indexed ordering. Clients cannot sort by arbitrary fields. |
| Page numbers with a capped count | Keeps page numbers; the count stops at a limit. | Custom code. The total is "10,000+", and pages beyond the cap return 404. |

A capped count is a small custom paginator, set as `django_paginator_class` on a `PageNumberPagination` subclass:

```python
from django.core.paginator import Paginator
from django.utils.functional import cached_property


class CappedCountPaginator(Paginator):
    max_count = 10_000

    @cached_property
    def count(self):
        # querysets only: SELECT COUNT(*) FROM (SELECT ... LIMIT 10001), bounded work
        return self.object_list[: self.max_count + 1].count()
```

!!! tip "Recommendation"
    Default to `PageNumberPagination` with a `max_page_size` for admin screens and small tables,
    where a total and page numbers help people. Switch to `CursorPagination` as soon as a table is
    large or grows fast, or the client scrolls or syncs instead of jumping to pages: feeds, activity
    logs, mobile lists, exports. Order it by `("-created", "-id")` with a matching index.
    Use `LimitOffsetPagination` only when a client really needs offsets, and set `max_limit`.

## Pitfalls

!!! warning "Cap the page size"
    `max_limit` (limit/offset) and `max_page_size` (page number and cursor, when
    `page_size_query_param` is set) default to `None`. Without them a client can ask for every row at once.

!!! warning "Cursor ordering must not change"
    Order by a value set once, such as a creation timestamp, never by `updated` or a score.
    A row whose value changes jumps between pages, so clients miss it or see it twice.
    DRF filters on the first ordering field and uses an offset only to step through equal values;
    that offset stops at `offset_cutoff = 1000`, so more than 1,000 rows with the same timestamp
    break paging. Add a unique field such as `id` as a tie-breaker.

!!! warning "`OrderingFilter` with cursor pagination"
    It works, but DRF rejects orderings with `__` lookups, and the
    [docs](https://www.django-rest-framework.org/api-guide/pagination/#details-and-limitations)
    advise restricting `ordering_fields`. Each field a client may sort by needs its own index.

!!! warning "Unordered querysets"
    Page number and limit/offset pagination on a queryset without `order_by()` return rows in
    whatever order the database picks, so pages can overlap. Django's paginator, which
    `PageNumberPagination` uses, warns with `UnorderedObjectListWarning`; limit/offset does not warn.
    Cursor pagination always applies its `ordering`.

!!! note "Only generic views paginate on their own"
    Pagination runs automatically in generic views and viewsets. In a plain `APIView`, call the
    paginator yourself.
