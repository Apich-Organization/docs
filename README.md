# Apich Organization Documentation (`docs.apich.org`)

Mintlify documentation portal for [Apich Organization](https://apich.org/).

## Editorial Scope

`docs.apich.org` is the **entry portal, architectural overview, project deep-dive hub, and organization policy home**.
Per-project guides are synced from repository documentation (architecture, formats, configuration, evaluation), while generated API references and release-specific manuals stay in their canonical homes (`docs.rs`, `aevia.apich.org`, `apich.org/projects/<slug>/`, and each project's GitHub repository), and every page here links directly to them.

## Structure

- `docs.json` — Mintlify config, navigation, and i18n (`en` default + `zh-Hans`).
- `index.mdx`, `quickstart.mdx`, `projects/**`, `guides/**`, `policies/**` — English portal, project overviews and deep-dive guides, and organization policies (Contributor Policy, Security Policy, Code of Conduct).
- `zh-Hans/**` — Simplified Chinese (`zh-Hans`) mirror.
- `images/` — Brand assets and benchmark figures.

## Local Development

```bash
npm i -g mint
mint dev            # preview at http://localhost:3000
mint broken-links   # validate internal links
```
