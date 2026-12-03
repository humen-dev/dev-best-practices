# Fix N+1 queries in the Django ORM

**TL;DR:** use `select_related` for foreign keys and one-to-one fields you read on every row,
`prefetch_related` for reverse foreign keys and many-to-many, and `Prefetch()` when the related
rows need a filter, an order or their own `select_related`. Pin the query count of every list
in a test, so the N+1 does not come back.

## Problem

```python
class Publisher(models.Model):
    name = models.CharField(max_length=100)


class Author(models.Model):
    name = models.CharField(max_length=100)


class Book(models.Model):
    title = models.CharField(max_length=200)
    published = models.DateField()
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")
    publisher = models.ForeignKey(Publisher, on_delete=models.PROTECT)
```

```python
for book in Book.objects.all():           # 1 query
    print(book.title, book.author.name)   # 1 more query per book
```

Related objects load lazily, on first access. 100 books cost 101 queries:
one for the list, and one per row. The reverse direction has the same problem:

```python
for author in Author.objects.all():       # 1 query
    print([b.title for b in author.books.all()])  # 1 more query per author
```

The loop is often hidden: a template that prints `{{ book.author.name }}`,
or a DRF nested serializer such as `author = AuthorSerializer()`.

## Solution

### Foreign key and one-to-one: `select_related`

```python
books = Book.objects.select_related("author", "publisher")
```

One query: Django adds a SQL `JOIN` and builds the related objects from the same rows.
Follow longer chains with `__`, for example `select_related("author__agent")`.

### Reverse foreign key and many-to-many: `prefetch_related`

```python
authors = Author.objects.prefetch_related("books")
```

Two queries: one for the authors, one for all their books (`WHERE author_id IN (...)`).
Django joins the two lists in Python and fills each `author.books.all()` from that cache.

### Filtered or ordered related rows: `Prefetch()`

```python
from django.db.models import Prefetch

recent_books = (
    Book.objects.filter(published__year__gte=2020)
    .select_related("publisher")
    .order_by("-published")
)
authors = Author.objects.prefetch_related(
    Prefetch("books", queryset=recent_books, to_attr="recent_books")
)

for author in authors:
    for book in author.recent_books:      # a list, no query
        print(book.title, book.publisher.name)  # no query: select_related above
```

Two queries in total. The `queryset` argument takes any queryset of the related model,
with `filter()`, `order_by()`, `select_related()` or `only()`. With `to_attr` the result is
stored as a plain list on a new attribute, and `author.books.all()` keeps its normal meaning.

### Django 6.1+: fetch modes

Django 6.1 added [fetch modes](https://docs.djangoproject.com/en/stable/topics/db/fetch-modes/),
which change what happens when code touches a field that is not loaded yet:

```python
books = Book.objects.fetch_mode(models.FETCH_PEERS)
```

- `FETCH_ONE` (the default): one query for that one instance, which is the N+1.
- `FETCH_PEERS`: one query that loads the field for the instance and all its "peers",
  the instances loaded by the same queryset. Most N+1 cases become two queries.
- `FETCH_RAISE`: raises `FieldFetchBlocked` instead of querying. Useful in tests and
  development to find lazy loads you missed.

They apply to foreign keys, one-to-one fields and their reverse accessors, deferred fields
and generic relations. They do not change the queries of related managers such as
`author.books.all()` or many-to-many, which still need `prefetch_related`.
The mode is copied to related objects loaded from those instances, so it covers the whole tree.
To make a mode the default for a model, return `super().get_queryset().fetch_mode(...)`
from a custom manager, as shown in
[Make a fetch mode the default](https://docs.djangoproject.com/en/stable/topics/db/fetch-modes/#make-a-fetch-mode-the-default-for-a-model-class).

## Detecting N+1

### In development: django-debug-toolbar

The [SQL panel](https://django-debug-toolbar.readthedocs.io/en/latest/panels.html#sql)
lists every query a page ran, with its time and a link to `EXPLAIN`.
An N+1 shows up as the same query repeated with a different id in the `WHERE` clause.
The toolbar is injected into HTML pages; for a JSON endpoint use DRF's browsable API or a test.

### In tests: pin the query count

=== "Django test runner"

    ```python
    from django.test import TestCase


    class BookListTests(TestCase):
        @classmethod
        def setUpTestData(cls):
            publisher = Publisher.objects.create(name="Acme")
            for i in range(3):
                author = Author.objects.create(name=f"Author {i}")
                Book.objects.create(
                    title=f"Book {i}", published="2024-01-01",
                    author=author, publisher=publisher,
                )

        def test_list_query_count(self):
            with self.assertNumQueries(1):
                rows = [(b.title, b.author.name) for b in book_list()]
            self.assertEqual(len(rows), 3)
    ```

    [`assertNumQueries`](https://docs.djangoproject.com/en/stable/topics/testing/tools/#django.test.TransactionTestCase.assertNumQueries)
    is defined on `TransactionTestCase`, so `TestCase` has it too.
    It also works with a function: `self.assertNumQueries(1, book_list)`.

=== "pytest-django"

    ```python
    import pytest


    @pytest.mark.django_db
    def test_list_query_count(django_assert_num_queries, books):  # books: a fixture with 3 rows
        with django_assert_num_queries(1) as captured:
            rows = [(b.title, b.author.name) for b in book_list()]
        assert len(rows) == 3
    ```

    [`django_assert_num_queries`](https://pytest-django.readthedocs.io/en/latest/helpers.html#django_assert_num_queries)
    yields a `CaptureQueriesContext`; `captured.captured_queries` holds the SQL when the test fails.
    `django_assert_max_num_queries` checks an upper bound instead of an exact number.

The test must consume the queryset (here, the list comprehension) inside the `with` block:
querysets are lazy, and an unevaluated one runs no query at all.

## Why it works

Each related object accessed lazily is its own query. `select_related` moves that work into
the main query with a `JOIN`. `prefetch_related` runs one query per relation for all rows at once
and matches the results in Python. Either way the number of queries no longer grows with the
number of rows. See [Database access optimization](https://docs.djangoproject.com/en/stable/topics/db/optimization/)
and the [`select_related`](https://docs.djangoproject.com/en/stable/ref/models/querysets/#select-related),
[`prefetch_related`](https://docs.djangoproject.com/en/stable/ref/models/querysets/#prefetch-related) and
[`Prefetch`](https://docs.djangoproject.com/en/stable/ref/models/querysets/#prefetch-objects) reference.

## Trade-offs

| Option | Pros | Cons |
|--------|------|------|
| `select_related` | One query. Nothing to keep in sync in Python. | Foreign key and one-to-one only. Each `JOIN` widens every row, and many joins on large tables can make one slow query. |
| `prefetch_related` | Works for reverse foreign keys, many-to-many and generic relations. Each query stays simple. | One extra query per relation. The `IN (...)` list grows with the page size. `filter()` on the prefetched manager skips the cache. |
| `Prefetch(queryset=..., to_attr=...)` | Filter, order and `select_related` the related rows. `to_attr` makes it obvious which data is prefetched. | More code. `to_attr` gives a list, not a manager. |
| `fetch_mode(FETCH_PEERS)` (6.1+) | Fixes lazy loads you did not list. No lookup names to keep up to date. | Django 6.1+ only. Does not cover many-to-many or reverse foreign keys. Queries still happen at access time, scattered through the code. |
| Leave it lazy | No code. | Fine for one object on a detail page; on a list, one query per row. |

!!! tip "Recommendation"
    In every list view, `select_related` each foreign key the template or serializer reads,
    and `prefetch_related` each collection. Use `Prefetch(..., to_attr=...)` as soon as the related
    rows need a filter or an order. Pin the query count of each list endpoint in a test with
    at least two rows. On Django 6.1+, `FETCH_PEERS` in a custom manager is a good safety net
    for the lazy loads you forget, not a replacement for the explicit lookups.

## Pitfalls

!!! warning "Chained methods skip the prefetch cache"
    `author.books.filter(...)`, `.order_by(...)` or `.exclude(...)` on a prefetched relation
    build a new queryset and query the database again, once per author.
    Filter in a `Prefetch()` queryset instead.

!!! warning "Test with more than one row"
    With one row, the N+1 version and the fixed version run the same number of queries.
    Create at least two, better three, rows so the test can tell them apart.

!!! warning "Deferred fields"
    `only()` and `defer()` also load lazily: reading a deferred field costs one query per row.
    Load every field the loop reads.

!!! note "Put the fix in the view"
    For DRF, add `select_related` and `prefetch_related` to the view's `get_queryset()`,
    where the queryset is built. A serializer cannot fix a queryset that is already evaluated.
