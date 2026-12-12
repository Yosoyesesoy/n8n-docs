# n8n-docs

Source for the n8n documentation site, docs.n8n.io. It's a MkDocs site built with the Material theme. Nearly all work here is writing and editing Markdown, so accuracy and consistency with the existing docs matter more than anything else. n8n closes low-quality or inaccurate contributions (see `CONTRIBUTING.md`), so check product behavior against the n8n source or changelog instead of guessing.

## Layout

- `docs/`: the pages. Images go in `docs/_images/`.
- `nav.yml`: the site navigation. A new page doesn't appear in the menu until it has an entry here. When you move or rename a page, update its entry.
- `docs/_redirects`: redirect rules, served by Cloudflare Pages. When a page moves or is deleted, add a redirect from the old path so existing links keep working. Put static redirects before dynamic ones, as the file's header says.
- `_snippets/`: reusable Markdown included with `--8<-- "_snippets/path/file.md"`. Edit the snippet, not the pages that include it.
- `document-templates/`: templates for node, credential, feature, tutorial and release-note pages. Start new pages of those kinds from the matching template.
- `mkdocs.yml`: theme, plugins and Markdown extensions. `_overrides/` holds theme overrides, and `_extra/` holds custom CSS and JS.
- `_submodules/insiders`: the private Material Insiders theme. It's only available to n8n members over SSH.

## Writing conventions

- Follow the Microsoft Writing Style Guide and the repo's Vale rules (`.vale.ini`, `styles/`). CI runs Vale on `docs/` and `_snippets/` for every pull request.
- Write callouts with the blocks syntax already used across the docs, for example `/// note | Title` … `///`. The available types are listed under `pymdownx.blocks.admonition` in `mkdocs.yml`.
- Keep tabs in code samples. They matter to people building nodes, and one tab equals four spaces (`.editorconfig`).
- Use relative links to other pages. CI runs the lychee link checker on changed files in `docs/`.
- Node docs: `docs/integrations/builtin/app-nodes/` or `trigger-nodes/`, in a file named `n8n-nodes-base.<node-name>.md`. Credentials go in `docs/integrations/builtin/credentials/`. Name operations exactly as the node names them, list OAuth first when a credential has several auth methods, and link to the external product's docs rather than documenting the product itself.
- Don't change the text courses (`docs/courses/`). n8n isn't accepting changes to them.

## Release notes

- 2.x notes go at the top of `docs/release-notes.md`. 1.x notes go in `docs/release-notes/1-x.md`. Follow `document-templates/release-notes.md` and the existing entries: an `## n8n@<version>` heading, the commits comparison link and the release date.
- The current stable and beta versions are set in `_snippets/self-hosting/installation/latest-next-version.md`. Update it when asked to change the stable or beta version.

## Building and previewing

```bash
pip install -r requirements.txt
pip install mkdocs-material          # without Insiders access; members install _submodules/insiders instead
NO_TEMPLATE=true mkdocs serve --strict   # or: mkdocs build --strict
```

- `--strict` matches the production build (`netlify.toml`), so treat its warnings as errors.
- `NO_TEMPLATE=true` skips fetching workflow-template data and makes local builds faster.
- Without Insiders, the build can fail on Insiders-only features. Leave `mkdocs.yml` as it is in commits: comment features out only for a local preview, then restore them.
- A full build is slow. For checking a small change, reading the rendered Markdown and checking links and snippet paths is usually enough.

## Commits and pull requests

Recent history uses conventional-style subjects: `docs: …`, `fix(docs): …`, `chore: …`, and `:rocket: Release note <version>` for release notes. A pull request should say what changed and why.
