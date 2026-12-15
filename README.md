# Palmagent Design System

[Browse the catalog](https://pds.palmagent.dev/) · [Components](https://pds.palmagent.dev/?path=/story/pds-colors--components) · [Contrast](https://pds.palmagent.dev/?path=/story/pds-colors--contrast)

Edit [the stories and tokens](https://github.com/incipienstation/palmagent/tree/develop/apps/web/src/design-system)
in Palmagent. This repository publishes the Storybook build from that public repository's
`develop` branch. The installer and signed updates have their own Pages deployment.

The [publication workflow](https://github.com/incipienstation/palmagent-pds/actions/workflows/pages.yml) checks for changes twice an hour.
It skips builds when the input fingerprint matches the last published catalog. GitHub may
delay scheduled runs. Use **Actions → Publish PDS → Run workflow** on `main` to force a fresh
build. [Check the live source revision](https://pds.palmagent.dev/revision.txt) to identify
the exact Palmagent commit used. After [60 days without repository activity](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule),
GitHub disables schedules on public repositories. If the workflow is disabled, select
**Enable workflow** before running it.

Only the deployment job can publish to Pages. The build checks out public source with
read-only permissions. Pull requests never trigger publication.
