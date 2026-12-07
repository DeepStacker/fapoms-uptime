# FAPOMS uptime check

A GitHub Actions workflow asks the live FAPOMS site every 15 minutes whether it is ready (database, Redis, storage, messaging). A failed run makes GitHub email the repository owner. It exists because the app cannot send its own alert when the app itself is down.

If GitHub pauses the schedule after 60 days without activity in this repository, re-enable it under Actions.
