---
name: update-github-info
description: Refresh Mona's GitHub Info page with practical, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page current with concise, practical developer guidance backed by official GitHub sources.
strict: true
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
tools:
  edit: 
  web-fetch: 
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
    - copilot
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info for Mona

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/ for current
GitHub Blog and Changelog material. Also fetch
https://awesome-copilot.github.com/workflows/ for relevant Awesome Copilot
workflows.

Select only new, verifiable items that support the page's practical developer
focus. Update `site/content/github-info.md` concisely; preserve its existing
editorial direction and cite the relevant source for each update. Do not invent
details or make unrelated edits.

When the page has a meaningful update, open one non-draft pull request for Mona
to review. Summarize the practical changes and source links in the PR
description. Do not merge the pull request or write directly to the base
branch; use the configured `create-pull-request` safe output.

If none of the sources provides a relevant, substantiated update, or the page
needs no change, call `noop` with a brief reason. If a required source or
repository file cannot be accessed, report the issue and do not propose
unsupported edits.
