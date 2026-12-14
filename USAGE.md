# Styleguide - Usage Guide

`styleguide` is a Markdown reference repository with no runtime package, CLI, or configuration variables. Use its documents directly as reference material or context when scaffolding and updating Python and iOS projects.

## Choosing Guides by Project Type

Select only the documents relevant to the project you are building.

### Python Package / CLI Tool

1. [python-project-structure.md](python-project-structure.md) — directory layout, `pyproject.toml`, `__init__.py`, `__main__.py`, `.gitignore`
2. [configuration.md](configuration.md) — environment variables, `.env`, and `~/.<project>/settings.yaml`
3. [cli-patterns.md](cli-patterns.md) — Click command groups and entry points
4. [code-style.md](code-style.md) — type hints, error handling, logging, naming
5. [documentation.md](documentation.md) — `README.md`, `USAGE.md`, and docstring conventions

### Python Web Application (FastAPI + SQLite + Frontend)

Include the package basics above, plus:

1. [fastapi-patterns.md](fastapi-patterns.md) — server layout, route organization, schemas, static files, uploads, background tasks
2. [database-patterns.md](database-patterns.md) — SQLite and Peewee ORM models, queries, transactions, migrations
3. [authentication.md](authentication.md) — session cookies, API keys, remember-me tokens, bcrypt via `passlib`
4. [frontend-patterns.md](frontend-patterns.md) — responsive layout, Tailwind CSS (CDN), vanilla JavaScript, Handlebars templates, Font Awesome

### Python API Client Library

1. [python-project-structure.md](python-project-structure.md)
2. [client-library.md](client-library.md) — client class structure, request wrappers, auth headers, error handling
3. [configuration.md](configuration.md)
4. [code-style.md](code-style.md)
5. [documentation.md](documentation.md)

### Native iOS App (SwiftUI)

Start with [ios/README.md](ios/README.md) and include:

1. [ios/project-structure.md](ios/project-structure.md) — flat source directory, `@main` App entry point, SwiftData, singleton managers, deployment
2. [ios/design.md](ios/design.md) — minimalist design tokens, materials, SF Symbols, native components
3. [ios/login-and-splash.md](ios/login-and-splash.md) — Commercial Cat splash screen, login view, Keychain Bearer token auth gate
4. [ios/code-style.md](ios/code-style.md) — Swift/SwiftUI headers, `MARK` sections, concurrency, error types, naming

## Using Guides as Context

Pass the relevant Markdown files directly to a coding assistant or concatenate them into a single context block:

```bash
# Example: collect context for a FastAPI + SQLite service
cat \
  python-project-structure.md \
  configuration.md \
  database-patterns.md \
  fastapi-patterns.md \
  authentication.md \
  code-style.md
```

```bash
# Example: collect context for a SwiftUI iOS app
cat \
  ios/project-structure.md \
  ios/design.md \
  ios/login-and-splash.md \
  ios/code-style.md
```

## Bundled Assets

The iOS splash screen mascot is stored at [ios/assets/commercial_cat.png](ios/assets/commercial_cat.png). Copy it into a new iOS app's `Assets.xcassets` catalog as the `commercial_cat` image set as described in [ios/login-and-splash.md](ios/login-and-splash.md).
