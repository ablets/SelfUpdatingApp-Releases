# SelfUpdatingApp releases

Public update feed for the Self Updating App (test setup until the Oxive update API is live).

- `version.json`: the app reads this to see if a newer build exists. Same shape as the
  `MobileAppUpdateApi/CheckForUpdate` response.
- APKs are attached to the [releases](../../releases).

## Publishing a new build

1. Build with a higher build number and the same signing key.
2. Create a release (tag `vX.Y.Z`) and attach `SELFUPDATE_LIVE_v{version}_{build}_{yyyyMMddHHmm}.apk`.
3. Update `version.json`: `VersionName`, `BuildNumber`, `DownloadUrl`, `FileSize`, `Sha256`
   (`Get-FileHash <apk> -Algorithm SHA256`), `ReleaseNotes`, `IsMandatory`.
