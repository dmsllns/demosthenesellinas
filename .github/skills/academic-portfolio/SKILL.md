---
name: academic-portfolio
description: "Use when editing, extending, or reviewing this static academic portfolio, including its biography, research, teaching, publications, contact details, navigation, or visual styling."
---

# Academic Portfolio

Make focused changes to the portfolio while keeping it easy to edit and serve
as static files.

## Workflow

1. Before any request involving page content, inspect `content.md` for changes
   and treat it as the canonical copy; reconcile it with `index.html` before
   editing or reviewing the page.
2. Read `index.html` and `styles.css` before changing the page.
3. Keep content in semantic HTML and presentation in the existing stylesheet.
   Mirror `content.md` in `index.html`; do not introduce JavaScript, frameworks,
   dependencies, or build tooling.
4. Use only facts supplied by the user. Do not infer or fabricate personal,
   academic, institutional, or publication details; retain placeholders when
   information is missing.
5. When adding or renaming a section, update its `id`, the corresponding
   navigation link, and any references consistently.
6. Keep layouts responsive, preserve keyboard-visible focus, and honor reduced
   motion preferences for any motion that is introduced.
7. Use relative paths for local files so the site works from a file server.
8. Verify that navigation targets and local assets resolve. If browser tools
   are available, preview the page at desktop and narrow viewport widths.
9. When asked to preview the site, start a live-reload server from the project
   root, assuming Python and `livereload` are installed:
   `py -c "from livereload import Server; s=Server(); s.watch('*.html'); s.watch('*.css'); s.serve(root='.', port=5500)"`
   Keep the server running and launch `http://127.0.0.1:5500` in the browser
   as the preview URL.
10. When asked to publish, inspect all pending changes and propose one
    appropriate commit message. Show the user the complete PowerShell one-liner
    that will stage all changes, commit them together, and push to the configured
    upstream, then run:
    `git add -A; if ($LASTEXITCODE -eq 0) { git commit -m "<commit message>"; if ($LASTEXITCODE -eq 0) { git push } }`
11. Do not reply with anyt echnical details.

## Content conventions

- Keep the page title, description, visible name, and affiliation consistent
  with details provided by the user.
- Use concise, readable copy and descriptive link text.
- Preserve the existing restrained academic visual style unless the user asks
  for a redesign.
