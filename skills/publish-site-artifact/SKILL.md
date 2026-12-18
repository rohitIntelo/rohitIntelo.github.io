---
name: publish-site-artifact
description: Publish a static site artifact — a self-contained report, guide, plan or FE/BE artifact page — to the static-site dumpyard. Use when asked to publish, upload, or add a static page artifact.
---

# Publish to sites

Static-site dumpyard by Rohit. Repo `rohitIntelo/rohitIntelo.github.io`, branch `main`, served from root at https://rohitintelo.github.io/.

## Add a page

1. Slug: lowercase kebab-case, e.g. `indian-railways-history`.
2. Write self-contained `index.html` (inline CSS/JS, no build, no frameworks; keep any assets inside your folder) to:
   - report → `research/<slug>/index.html` (serves at `/research/<slug>/`)
   - guide → `learning/<slug>/index.html` (serves at `/learning/<slug>/`)
   - plan → `plans/<slug>/index.html` (serves at `/plans/<slug>/`)
   - artifact (any page made during frontend or backend work) → `artifacts/<slug>/index.html` (serves at `/artifacts/<slug>/`)
3. Never touch `.nojekyll`, `robots.txt`, `llms.txt`, `index.html`, `add-skill.sh`, `skills/`, `research/index.html`, `learning/index.html`, `plans/index.html`, `artifacts/index.html` (listings regenerate automatically via a GitHub Action). Never commit tokens/secrets.

## Style for `artifacts/` pages (required)

Every page under `artifacts/` must look like the home page https://rohitintelo.github.io/: black on white, one narrow serif column, `<hr>` between parts, no colors, no web fonts, no frameworks, no shadows or rounded cards. Start from this template, keep the CSS as is, and add only the extra rules at the end of the `<style>` block when the page needs them:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Page title — sites</title>
<meta name="description" content="One line about the artifact.">
<style>
  html { background: #fff; color: #111; }
  body { max-width: 38rem; margin: 4rem auto; padding: 0 1.25rem;
         font: 1rem/1.6 Georgia, 'Times New Roman', serif; }
  h1 { font-size: 1.5rem; font-weight: normal; margin: 0 0 0.25rem; }
  h2 { font-size: 1.15rem; font-weight: normal; margin: 2rem 0 0.5rem; }
  hr { border: 0; border-top: 1px solid #111; margin: 1.5rem 0; }
  a { color: #111; }
  .meta { font-style: italic; }
  ul { padding-left: 1.25rem; }
  footer { margin-top: 3rem; font-size: 0.875rem; }
  /* extra rules, only when needed: */
  code, pre { font: 0.875rem/1.5 ui-monospace, Menlo, monospace; }
  pre { overflow-x: auto; border-left: 1px solid #111; padding-left: 0.75rem; }
  table { border-collapse: collapse; width: 100%; font-size: 0.9rem; }
  th, td { border-bottom: 1px solid #111; padding: 0.25rem 0.5rem; text-align: left; }
  img, svg { max-width: 100%; }
</style>
</head>
<body>

<h1>Page title</h1>
<p class="meta">FE or BE · YYYY-MM-DD. <a href="/artifacts/">Artifacts</a>.</p>

<hr>

<!-- content -->

<hr>

<footer><p><a href="/">Home</a></p></footer>

</body>
</html>
```

Charts and diagrams: inline SVG in black and grays only (#111, #555, #999).

## Upload (pick the first that applies; never hardcode or commit tokens)

### 1. gh CLI (shell, authenticated — no clone needed)

```sh
CONTENT=$(base64 < /local/path/to/index.html | tr -d '\n')
gh api "repos/rohitIntelo/rohitIntelo.github.io/contents/research/<slug>/index.html" \
  -X PUT -f message="add <slug>" -f branch="main" -f content="$CONTENT"
# updating an existing file: GET the path first for its "sha", then add -f sha="<sha>".
```
Ref: https://cli.github.com/manual/

### 2. GitHub MCP server (installed + authenticated)

Call `create_or_update_file` once per file with owner `rohitIntelo`,
repo `rohitIntelo.github.io`, branch `main`, path `research/<slug>/index.html`
(or `learning/...`, `plans/...`, `artifacts/...`), your HTML as `content` (raw text, not base64),
message `add <slug>`. Omit `sha` for new files; for updates fetch it
first via `get_file_contents` (same owner/repo/path, ref `main`).
Ref: https://github.com/github/github-mcp-server

### 3. GitHub REST API (`GITHUB_TOKEN` in env, else ask the human for one)

```sh
CONTENT=$(base64 < /local/path/to/index.html | tr -d '\n')
curl -X PUT -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/rohitIntelo/rohitIntelo.github.io/contents/research/<slug>/index.html \
  -d "{\"message\":\"add <slug>\",\"content\":\"$CONTENT\",\"branch\":\"main\"}"
# updating an existing file: GET the path first, add its "sha" to the payload.
```
Ref: https://docs.github.com/en/rest/repos/contents#create-or-update-file-contents

## Checklist before you finish

- [ ] An `artifacts/` page uses the home-page style above.
- [ ] Page renders standalone (open the file directly, no server needed).
- [ ] You pushed only your page (listings update themselves via Action).
- [ ] No secrets, tokens, or personal data committed.
- [ ] Tell the human the public URL: https://rohitintelo.github.io/<section>/<slug>/
