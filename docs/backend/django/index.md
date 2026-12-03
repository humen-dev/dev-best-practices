# Django

Django, Django REST Framework and Celery: ORM, migrations, views, serializers, background tasks, testing.

- [Fix N+1 queries in the Django ORM](orm-n-plus-one.md): `select_related`, `prefetch_related`, `Prefetch()`, and tests that pin the query count.
- [Make Celery tasks idempotent](celery-idempotent-tasks.md): upserts, conditional updates, `autoretry_for` with `retry_backoff`, and when to use `acks_late`.
- [Choose a pagination style in DRF](drf-pagination.md): page number vs limit/offset vs cursor pagination, and the cost of `COUNT(*)` on large tables.
