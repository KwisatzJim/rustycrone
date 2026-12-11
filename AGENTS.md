# Contributor guidance

Preserve private backups, stale-crontab checks and install read-back. Keep job
data in the validated request path when changing user or root operations.
Never put supplied cron commands into the privileged authorization shell command.

Run `npm run check`, `npm test` and `npm run build:check` with locked dependencies.
Validate changes with synthetic crontab text and the simulated interface. Keep
live user and root crontabs, authorization prompts and installations out of routine
tests. Put schedule classification fixtures in `tests/cron-schedule-cases.json`
so the JavaScript and Rust parsers use the same cases.
