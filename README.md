# Shared workflows

[`dependency-updates.yml`](.github/workflows/dependency-updates.yml) holds the rules for
Dependabot's pull requests in every repository that calls it. Every open one ends
up merged or closed. Change `MIN_UPDATES`, `MAX_WAIT_DAYS` or `STALE_DAYS` there and
they change everywhere.

| Pull request | What happens |
| --- | --- |
| Security fix | Merged as soon as the repository's checks, smoke test included, pass |
| Other updates | Merged once 3 are waiting, or one has been out 14 days, and the checks pass |
| One package that a group also updates | Closed |
| One package whose checks failed twice | Closed; Dependabot offers the next version |
| A group or security fix whose checks failed | Left open for a person |
| No check result, or a conflict, for 3 days | Closed; Dependabot opens a fresh one if needed |

Minor and patch updates come in one group pull request; each major update comes on
its own. Dependabot looks for updates every two days, from each repository's
`.github/dependabot.yml`.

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
it also fails if a matching line appears in the app's output. A failed group stays
open for a person instead of being merged.

Each repository's `dependabot.yml` also sets a `cooldown`. A new version waits a
few days before Dependabot offers it, so a broken release, or a release whose
adapters haven't caught up yet, is usually fixed or withdrawn before it reaches
us. Security fixes skip the cooldown.

## GitHub Actions updates

Updates of GitHub Actions change workflow files, which a workflow's own token can't
merge. They are merged when the repository or organization has a
`DEPENDENCY_MERGE_TOKEN` secret: a fine-grained token with read and write access to
contents, pull requests and workflows. Without it, they wait for a person.
