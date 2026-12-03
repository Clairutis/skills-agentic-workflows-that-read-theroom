---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
engine:
  id: copilot
  copilot-sdk: true
  model: auto
---

# Update Mona's GitHub Info website

Before making changes, read `notes/mona-notes.md` and follow Mona's editorial
guidelines.

Use web-fetch to read external public guidance and these official sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Use GitHub repository API tools to read repository guidance and reference files.
Do not use terminal, CLI, or sandboxed commands to read repository guidance or
reference files.

Update `site/content/github-info.md` with concise, practical updates. Keep
summaries short, prefer guidance that helps developers learn GitHub faster, and
mention the source whenever content comes from the GitHub Blog or GitHub
Changelog.

Open a pull request for Mona to review using safe-outputs with
`create-pull-request`. Use a pull request title that mentions Mona or GitHub
Info. Do not write directly to `main`; rely on `safe-outputs` with
`create-pull-request`.
