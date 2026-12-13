# SelfUpdatingApp releases

Public update feed for the Self Updating App (test setup until the Oxive update API is live).

- Each [release](../../releases) has the APK and a `version.json`. The app (v1.0.4+) reads
  `releases/latest/download/version.json`, which always points at the newest release.
  Same shape as the `MobileAppUpdateApi/CheckForUpdate` response.
- `version.json` on `main` is a copy for v1.0.3 and older, which read it through
  raw.githubusercontent.com (cached for up to 5 minutes).

## Publishing a new build

Run `scripts/release-github.ps1` in the app repo. It creates the release here with the
APK and `version.json`, then updates the copy on `main`.
