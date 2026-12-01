# Monthly-Accomplisment-Tracker-BNL-FY27

Monthly highlights for FY27, published with GitHub Pages:
https://rahmans1.github.io/Monthly-Accomplisment-Tracker-BNL-FY27/

## Layout

| Path | What |
|---|---|
| `_months/YYYY-MM.md` | One month: front matter only (summary, stats, per-project items) |
| `_config.yml` | Site title, owner line and the project columns |
| `index.html` | Template that renders every month, newest first |
| `assets/style.css` | Styles, light and dark |

## Add a month

Copy the latest file in `_months/` to `_months/YYYY-MM.md` and edit it:

```yaml
---
month: 2026-12         # sort key and page anchor
title: December 2026
summary: One sentence for the month.
stats:                 # up to four; project is g4, panda or ops
  - project: ops
    value: "7"
    label: what the number counts
projects:
  g4:
    sub: short context line
    items:              # milestones only, two to four per project
      - One milestone per line. `code` and *emphasis* render.
  panda: ...
  ops: ...
---
```

Quote any value that contains `: ` or starts with a digit you want kept as text. A project left out of a month is not shown for it.

## Preview locally

```bash
bundle exec jekyll serve   # with the github-pages gem
```
