# Immidit app config

Live data for the Immidit mobile app, served by GitHub Pages.

`services.json` holds the services, prices and FAQs shown in the app. The app reads it from
https://farman-immidit.github.io/app-config/services.json

## Changing a price or a service

1. Edit `services.json` and push to `main`.
2. GitHub Pages republishes it within a few minutes. Installed apps pick it up the next time
   they are opened, with no app release.

Keep the file valid JSON in the same shape. The app ignores a file it cannot read, and a single
service with a wrong or missing field is left out, so check the app after a change.

Also copy the change into `src/features/services/data/bundledCatalog.json` in the app repo:
that copy ships inside the app and is what a new install shows before its first fetch.

A service added here that the app has no picture for shows its category icon until an app
update adds the picture.

## One-time setup

Repository Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
