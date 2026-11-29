# issue-queue

Issues waiting to be published. `.github/workflows/issue-queue.yml` on `main` takes the
first files in `queue/` (sorted by name) every Monday, opens one issue per file and
removes the file from this branch.

File format:

```
title: Short title
labels: bug,good first issue,area: mcp
---
Issue body in Markdown.
```
