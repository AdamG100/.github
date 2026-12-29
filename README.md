# Shared workflows

[`dependency-updates.yml`](.github/workflows/dependency-updates.yml) holds the rules for
Dependabot's pull requests in every repository that calls it. Each one is merged,
closed, or listed in an issue for you. Change `MIN_UPDATES`, `MAX_WAIT_DAYS` or `STALE_DAYS` there and
they change everywhere.

| Pull request | What happens |
| --- | --- |
| Security fix | Merged as soon as the repository's checks, smoke test included, pass |
| Other updates | Merged once 3 are waiting, or one has been out 14 days, and the checks pass. One is merged in each run |
| One package that a group also updates | Closed |
| One package whose checks failed twice | Closed with a comment that mentions you; Dependabot offers the next version |
| A group or security fix whose checks failed | Left open and listed in the issue |
| No check result, or a conflict, for 3 days | Dependabot is asked to recreate it (needs the token below), then it is listed in the issue |

Minor and patch updates come in one group pull request; each major update comes on
its own, and merges by itself too once its checks pass. The 14 days of a major
update count from the first pull request for that major version. Dependabot looks for updates every two days, from each repository's
`.github/dependabot.yml`.

Security fixes are never closed, because Dependabot doesn't offer a release again
once its pull request is closed.

## Alerts

GitHub sends no email when a run that a bot started fails. So problems are raised as
an issue in the repository they happened in. It mentions you, which GitHub emails you
about, and it closes by itself once the problem is gone. [`alert`](alert/action.yml)
does that.

| Issue | Opened when |
| --- | --- |
| The live site is broken | A deploy fails, or a page of the live site returns an error or doesn't answer |
| The release failed | A merge to the default branch could not be built or published |
| Dependency updates need attention | An update needs you, or a security alert has been open for more than a day |
| Merged updates were not deployed | The deploy could not be started after a merge |

A repository with a live site calls [`site-check.yml`](.github/workflows/site-check.yml)
after each deploy and on a schedule. Give its workflow file as `deploy-workflow` to
`dependency-updates.yml`, since a merge by a workflow starts no other workflow:

```yaml
on:
  push:
    branches: [main]
  schedule:
    - cron: "15 */6 * * *"
  workflow_dispatch:
jobs:
  check:
    uses: AdamG100/.github/.github/workflows/site-check.yml@main
    permissions:
      checks: read
      issues: write
    with:
      url: https://example.com
      paths: / /about
      deploy-check: "Workers Builds: example"
```

A repository that publishes an image instead uses `alert` in a last job of its release
workflow. A caller of `dependency-updates.yml` grants `issues: write` and
`vulnerability-alerts: read` along with its other permissions.

## The checks must run the app

An update is only as safe as the checks it has to pass, and a merge to the default
branch goes straight to production. A build that passes is not enough: Next.js
16.5.0 built cleanly on mcjarfiles.com and then answered every request with a 500
(7 Dec 2026), because the adapter it runs on didn't support it yet.

So every repository that calls `dependency-updates.yml` should list, in
`check-workflows`, a workflow that starts the built app and requests a few pages.
[`smoke-test`](smoke-test/action.yml) does that:

```yaml
- run: npm run build
- uses: AdamG100/.github/smoke-test@main
  with:
    start: node server.js
    url: http://127.0.0.1:3000
    paths: / /api/health
```

It fails if any path answers 400 or above, or never answers. With `error-pattern`,
it also fails if a matching line appears in the app's output. An update that fails is not
merged.

Each repository's `dependabot.yml` also sets a `cooldown`. A new version waits a
few days before Dependabot offers it, so a broken release, or a release whose
adapters haven't caught up yet, is usually fixed or withdrawn before it reaches
us. Security fixes skip the cooldown.

## GitHub Actions updates

Updates of GitHub Actions change workflow files, which GitHub can refuse to let a
workflow's own token merge. The own token is tried first. If it is refused, the
`DEPENDENCY_MERGE_TOKEN` secret is used when the repository or organization has one: a
fine-grained token with read and write access to contents, pull requests and
workflows. Without it, the update is listed in the issue. The token is also used to ask Dependabot to recreate a pull request
that is stuck, since it takes no commands from a workflow's own token.
