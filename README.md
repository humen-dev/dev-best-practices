# Dev Best Practices

Engineering notes on development best practices and tips: a personal knowledge base,
published as an MkDocs site.

**Read it at <https://humen-dev.github.io/dev-best-practices/>.**

## Sections

- **Backend**: Django, Django REST Framework, Celery.
- **GitHub**: account privacy and repository settings worth copying.
- **Frontend** and **Security**: planned, not published yet.

## How the notes are written

Most problems have more than one fix, and the right one depends on the project.
So a note does not stop at step-by-step instructions. It compares the options
in an `Option | Pros | Cons` table and ends with a recommendation: which option to pick, and when.

Every note follows the same shape: TL;DR, Problem, Solution, Why it works, Trade-offs, Pitfalls.
Setting names, versions and behaviour are checked against the official docs, which each note links.

## Local preview

Needs [uv](https://docs.astral.sh/uv/). Python 3.13 is pinned in `.python-version`.

```bash
uv run mkdocs serve            # live preview at http://127.0.0.1:8000
uv run mkdocs build --strict   # what CI runs; fails on broken links and anchors
```

## Contributing

1. Create a branch named `docs/<topic>`.
2. Add a note in `docs/`, following the layout and template in [docs/contributing.md](docs/contributing.md).
   The site menu follows the folder tree, so `mkdocs.yml` does not need editing.
3. Run `uv run mkdocs build --strict`, then open a pull request.

CI builds every pull request with `--strict`. A merge to `main` publishes the site to GitHub Pages
(`.github/workflows/deploy.yml`).
