# Runbook

Waypoint, a link shortener, runs in Azure App Service as `app-waypoint-arman`, in the resource
group `ArmanTingelholm`. Its address is https://app-waypoint-arman.azurewebsites.net. Everything
in Azure is created from `infra/main.bicep`, so the environment can be rebuilt from an empty
resource group.

## Deploy

Push to `main`. Pushes that only change `.md` files or `docs/` are skipped.

    git push

The pipeline logs in to Azure with OIDC, applies the Bicep template, builds and tests, deploys the
app, and runs a smoke test that asks `/health` until it answers with the commit that was just
deployed.

It worked when the run is green under Actions, and `/health` shows your commit:

    curl -s https://app-waypoint-arman.azurewebsites.net/health

## Roll back

Revert the bad commit and push. The revert is an ordinary commit, so the pipeline deploys it like
any other change.

    git revert --no-edit <sha>
    git push

Or re-run the last green deploy, which puts the same artifact back:

    gh run list --workflow "Infra and Deploy Pipeline" --status success --limit 5
    gh run rerun <id>

The old version is back when the run is green and `/health` shows the old commit id.

## Logs

Live:

    az webapp log tail --name app-waypoint-arman --resource-group ArmanTingelholm

Older: the app's console and HTTP logs go to a Log Analytics workspace, set up by the
`diagnosticSettings` resource in `infra/modules/app-service.bicep`. Open it in the portal under
Logs.

    az monitor log-analytics workspace list --resource-group ArmanTingelholm --output table

`AppServiceHTTPLogs` has a `CIp` column with the caller's IP address, which is personal data.
Select the columns you need with `project` before copying anything out of Azure.

## Why it is built this way

OIDC instead of a stored secret: there is no long-lived password to leak, and the federated
credential trusts only this repository on branch `main`.

Bicep applied on every deploy: the repo is the truth, and anything changed by hand in the portal
is overwritten on the next run. That is what let the whole environment be rebuilt from an empty
resource group on 2026-12-11.

A smoke test that requires the commit id, not just a 200: App Service keeps serving the old
version for a while after a deploy. On 2026-11-04 the first six attempts answered 200 from the old
code.

## Last tested

2026-12-11: deployed commit dbbe7a2 with the steps above, and it worked. `/health` answered with
that commit id.

## Evidence

2026-11-04: commit 7d4cbd3, "feat: report health from the environment", broke the app and the
pipeline went red at 12:30. I rolled back with `git revert --no-edit HEAD` and pushed. The revert
became commit c994364, and that run went green at 13:16:

    The answer must contain: c99436492dee3c067676e9f2e46a5a85c323a70d
    Attempt 1 of 30: status 200, but without the expected text. Waiting 5 s...
    OK: the app answered 200 on attempt 7.

The first six attempts got 200 from the old code that was still running. The smoke test only
passed once the reverted version answered with its own commit id. Both runs are under Actions.

A second incident, from 2026-11-30, is written up in [incident-report.md](incident-report.md).
