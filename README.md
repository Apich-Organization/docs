# Apich Organization Documentation (`docs.apich.org`)

Mintlify documentation portal for [Apich Organization](https://apich.org/).

## Editorial Scope

`docs.apich.org` is the **entry portal, architectural overview, and foundational guide hub**.
Full API references and rapidly-iterating manuals stay in their canonical homes (`docs.rs`, `aevia.apich.org`, `apich.org/projects/<slug>/`, and each project's GitHub repository), and every page here links directly to them.

## Structure

- `docs.json` — Mintlify config, navigation, and i18n (`en` default + `zh-Hans`).
- `index.mdx`, `quickstart.mdx`, `projects/*.mdx`, `guides/*.mdx` — English portal & overviews.
- `zh-Hans/**` — Simplified Chinese (`zh-Hans`) mirror.
- `images/` — Brand assets and benchmark figures.

## Local Development

```bash
npm i -g mint
mint dev            # preview at http://localhost:3000
mint broken-links   # validate internal links
```
