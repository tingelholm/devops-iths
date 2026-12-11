# Incident report

## Timeline
All times 2026-11-30, local. Times marked ~ are approximate. Log timestamps below are UTC, one
hour behind.

- 23:02 Pushed a6678fc, "feat: log a database error as one line"
- 23:09 Pipeline red. The smoke test failed all 30 attempts: 24 answered 503, 4 did not answer,
  and the first 2 were an older version still running
- ~23:30 Removed the connection string I had broken on purpose, and restarted the app. Still 503
- 23:38 The log stream showed the app failing in Node's module loader, before any of its own
  code ran
- ~23:39 `node --check src/server.js` named the error
- 23:42 Pushed 498859a, "fix: remove duplicate store declaration"
- 23:45 Pipeline green, the app answers 200 again

From the push to the app answering again: 43 minutes.

From the failed run, Actions run 46522963061:

    The answer must contain: a6678fc552d08f3e8bd3cfb3c73ea221aff2f537
    Attempt 1 of 30: status 200, but without the expected text. Waiting 5 s...
    Attempt 5 of 30: status 503. Waiting 5 s...
    Attempt 30 of 30: status 503. Giving up.
    FAILED: no good answer after 30 attempts.

## Cause
`src/server.js` declared `store` twice: I added the new `let store` block and left the old
`const store = await openStore()` in place. A file that cannot be parsed never runs, so the app
never started and App Service answered 503.

    SyntaxError: Identifier 'store' has already been declared

The pipeline let it through because nothing in it reads `server.js`. The tests start the app from
`app.js`.

## Explanations ruled out
- The connection string I broke on purpose in Module 08. I removed it, checked that it was gone,
  and restarted the app. It still answered 503.

      $ az webapp config appsettings list --name "$APP_NAME" \
          --resource-group "$RESOURCE_GROUP" --query "[].name" --output tsv
      SCM_DO_BUILD_DURING_DEPLOYMENT

- The new `process.exit(1)` killing the app on any error from `openStore()`. The log stream showed
  the crash came from Node's module loader, which runs before any of my own code:

      2026-11-30T22:37:36Z  at #translate (node:internal/modules/esm/loader:438:20)
      2026-11-30T22:37:36Z  at ModuleLoader.loadAndTranslate (node:internal/modules/esm/loader:511:12)

What was left was the file itself, so I parsed it instead of running it.

## What I am doing about it
- `scripts/build.sh` runs `node --check src/server.js` before `npm ci`. Done, commit dbbe7a2.

## Improvement, measured
Before: nothing in the pipeline parsed `src/server.js`, and the error only showed when Azure tried
to start the app, 6m42s after the push.
After: `node --check` runs in the build step and fails the build before anything is deployed.

    $ time node --check src/server.js
    real    0m0.129s

    $ node --check /tmp/broken.js
    SyntaxError: Identifier 'port' has already been declared
    exit code: 1

## AI support
I asked why the pipeline was red. It gave me the commands for reading the log stream and the app
settings, which helped. It named a wrong cause twice: first the connection string, then
`process.exit(1)`. I did not accept either, kept looking, and found the syntax error.
