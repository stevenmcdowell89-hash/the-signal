# The Signal

A personal weekly magazine and daily brief, researched, written, designed and published by Claude Code with no manual steps.

- **Weekly issue:** a scheduled Claude Code session runs every Sunday. It researches the week, writes and lays out the issue, checks it against quality gates and publishes. Cloudflare deploys from `main`.
- **Daily Brief:** a lighter daily edition built from news feeds (`functions/daily`).
- **Special editions:** the pipeline picks its own format when the calendar calls for it, such as a season review when a league ends.

## How it's built

- A Cloudflare Worker serves the issues, an archive and an installable app with push notifications.
- The pipeline is a Claude Code skill (`.claude/skills/the-signal`) with an editorial spec, a design system and quality gates. Failed gates trigger a repair pass before publishing.
- Run state lives in `state/`, so each unattended run carries on from the last one.

## My role

I wrote the brief, specs and acceptance criteria, and reviewed the output. Claude Code wrote the code. Design decisions and reviews are recorded in `docs/`.
