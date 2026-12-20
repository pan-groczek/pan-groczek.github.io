# pan-groczek.github.io

A collection of small, self-contained single-file web tools.

The site is served at [https://pan-groczek.github.io](https://pan-groczek.github.io). GitHub Pages publishes the root of `main` as static files, with no build step.

## Add a tool

1. Add a self-contained HTML file at `tools/<slug>.html`. Keep CSS and JS inline so the page works on its own.
2. Register it in `tools.json` with `title`, `description`, `file`, and optional `tags`.

Example:

```json
{
  "title": "X Post Counter",
  "description": "Count characters, words, lines, and X/Twitter post length.",
  "file": "tools/x-post-counter.html",
  "tags": ["text", "counter", "x"]
}
```

The landing page reads `tools.json` and lists every registered tool.
