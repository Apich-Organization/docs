# Agent Instructions (`docs.apich.org`)

## Purpose & Boundaries

- **Portal + content hub**: `docs.apich.org` hosts architecture overviews, quickstarts, cross-project guides, per-project deep-dive guides synced from repository docs, and organization policies. Mintlify Pro's AI review checks for stale content, so synced guides may cover substantive topics (architecture, formats, configuration, evaluation) in depth.
- **Canonical links**: Always point full API references and release-specific manuals to their canonical homes (`docs.rs`, `aevia.apich.org`, `apich.org/projects/<slug>/`, or the project's GitHub repository).
- **Avoid churn**: Do not duplicate per-symbol API docs or hardcode volatile patch versions in prose.

## Structure & Localization

- Configuration lives in `docs.json` (`theme: "mint"`, `navigation.languages`: `en` default + `zh-Hans`).
- Keep English (`index.mdx`, `quickstart.mdx`, `projects/`, `guides/`, `policies/`) and Simplified Chinese (`zh-Hans/**`) in sync.
- Prefix internal links in Chinese pages with `/zh-Hans/` so readers stay in the active locale.

## Writing & Formatting

- Be concise, direct, and grounded in actual repository source code.
- Escape `<` / `>` outside backticks or fenced code blocks in `.mdx` files (MDX parses raw `<...>` as JSX).
- Quote Mermaid node labels containing parentheses, brackets, slashes, or colons.
- Store visual assets under `images/` and reference them with root-relative `/images/...` paths.

## Verification

Before committing or pushing, run:

```bash
mint broken-links
```
