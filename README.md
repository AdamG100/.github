# Shared workflows

[`dependency-updates.yml`](.github/workflows/dependency-updates.yml) holds the rules for
Dependabot's pull requests in every repository that calls it. Each one is merged,
closed, or listed in an issue for you. Change a rule or `STALE_DAYS` there and it
changes everywhere.

Updates are collected through the day and go out together between midnight and 06:00
South African time. The run at about 01:00 merges what is ready, with one deploy at the
end. The runs at about 03:00 and 05:00 do the same for what couldn't go in the one
before, and deploy nothing if nothing is left. Only security fixes don't wait. To send the waiting updates out sooner, run a repository's "Dependency
updates" workflow by hand.

| Pull request | What happens |
| --- | --- |
| Security fix | Merged as soon as the repository's checks, smoke test included, pass |
| Other updates | Held for the nightly runs. Each merges every one whose checks passed, with at most one major update a run |
| Conflicts with an update merged in the same run | Goes in a later run, after Dependabot has rebased it and the checks have run again |
| One package that a group also updates | Closed |
| One package whose checks failed twice | Closed with a comment that mentions you; Dependabot offers the next version |
| A group or security fix whose checks failed | Left open and listed in the issue |
| No check result, or a conflict, for 3 days | Dependabot is asked to recreate it (needs the token below), then it is listed in the issue |

Minor and patch updates come in one group pull request per ecosystem (npm, pip); each
major update comes on its own, so a breaking one can't hold the rest back. Updates of
GitHub Actions come in one pull request, major ones included. Dependabot looks for
updates at midnight South African time, from each repository's `.github/dependabot.yml`.
The checks then have an hour to finish before the first run.

A repository's `.github/workflows/dependency-updates.yml` sets the times of the runs:

```yaml
schedule:
  # 01:05, 03:05 and 05:05 in South Africa. GitHub can start them some minutes late.
  - cron: "5 23,1,3 * * *"
```

Each update is tested on its own pull request, not together with the others that are
merged in the same run.

A host that deploys every push, such as Cloudflare for mcjarfiles.com, still sees one
push for each pull request merged, minutes apart at most.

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
