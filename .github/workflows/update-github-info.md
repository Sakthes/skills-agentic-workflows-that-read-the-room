---
name: update-github-info
description: Refresh the GitHub Info page with concise, practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page useful and current with concise, sourced guidance for developers.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[GitHub Info] "'
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Then web-fetch each source:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent items that offer practical guidance for developers. Update only `site/content/github-info.md`; keep additions concise and avoid repeating existing content. Support every new claim with a direct link to its source, and identify whether it comes from the GitHub Blog, Changelog, or Awesome Copilot.

If there is no useful, verifiable update, make no file changes and use `noop` with a brief reason. Otherwise, propose the change through the configured pull-request safe output only. Do not write directly to the base branch. In the pull request description, summarize the update, cite its sources, and ask Mona to review it.
