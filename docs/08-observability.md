# Observability

## Where the logs go

App Service writes platform logs on its own, but they go nowhere until you say where. A
**Log Analytics workspace** is that place, and a **diagnostic setting** connects the app to
it. Without the setting the workspace stays empty.

Both are in Bicep: `log-analytics.bicep` creates the workspace, and the diagnostic setting
sits in `app-service.bicep` with the workspace id passed in from `main.bicep`.

Two categories are on: `AppServiceHTTPLogs`, one row per request, and
`AppServiceConsoleLogs`, whatever the app prints. Platform logs need no code change.

## Asking the logs something

KQL is the query language, and `|` passes the result from one row to the next:

```
AppServiceHTTPLogs
| where TimeGenerated > ago(1h)
| where CsHost !contains ".scm."
| summarize requests = count()
```

The `.scm.` filter matters. Those rows come from Kudu, App Service's own deployment service,
not from my app.

## The alert

An alert nobody can act on is worse than none, because people learn to ignore them. Mine
fires on more than five server errors in five minutes and mails me. Server errors are
something users notice; `/health` answering 200 only says the app is up, not that it works.

Two parts in `alerts.bicep`: the **action group** is who gets the alert, kept separate so
more alerts can reuse it, and the **alert rule** runs the query and fires.

The email address is personal data, so it is not in any file. The pipeline reads it from a
GitHub variable as `ALERT_EMAIL`.

## Testing it

An alert works only once you have seen it fire. I set a connection string to a database
server that does not exist, so the app never started and every request got 503.

```
Fired:Sev2 Azure Monitor Alert high-error-rate on log-waypoint-arman
```

Two independent checks caught it: the smoke test when the pipeline deployed, and the alert
five minutes later.

## Structured logging

Without a database the app wrote about thirty lines of stack trace, impossible to count. Now
it writes one line with named fields:

```javascript
console.error(JSON.stringify({ level: 'error', event: 'database_unreachable', error: error.message }))
```

Which makes this work:

```
AppServiceConsoleLogs
| where ResultDescription startswith "{"
| extend entry = parse_json(ResultDescription)
| summarize attempts = count() by event = tostring(entry.event)
```

```
database_unreachable   5
```

The point is not that JSON is easier for me to read, but that a program can read it. A
sentence in prose cannot be grouped and counted.

## What the AI got wrong

I pasted the 503 rows into an AI tool and asked for the likeliest cause. It said the app had
crashed, was restarting, or had run out of resources.

Partly right, confidently wrong. The app had crashed, but I had broken the connection string
myself. It could not have known: the rows only showed 503, and the cause was in the console
logs and the app settings, which it never saw.

A tool answers from what you show it, and sounds just as certain when it guesses as when it
knows.

Note on what I pasted: `AppServiceHTTPLogs` has a `CIp` column, the caller's IP address,
which is personal data. `project` picks only the columns needed.

## One more thing this module caught

The pipeline went red and I assumed it was the broken connection string. It was two problems
at once: that, and a syntax error in `src/server.js` where the old `const store` line was
left in next to the new one.

`node --check src/server.js` found it in a second. The pipeline's tests did not, because they
never run `server.js`.
