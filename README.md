# Self-updating Android apps from GitHub Releases

How a Flutter Android app can update itself using a public GitHub repository that
holds only release files: an APK and a small `version.json`. No server, and no
app source code in the public repository.

- [How it works](#how-it-works)
- [The update feed](#the-update-feed-versionjson)
- [Optional and mandatory updates](#optional-and-mandatory-updates)
- [Add it to an app](#add-it-to-an-app)
- [Publish a release](#publish-a-release)
- [One repository, one app](#one-repository-one-app)
- [Troubleshooting](#troubleshooting)

## How it works

```
 private repo (source)          public repo (releases only)              phone
 ---------------------          ---------------------------              -----
 build signed APK  -- publish --> release: app.apk + version.json <-- 1. read version.json
                                                                       2. newer build?
                                                             --------> 3. download APK
                                                                       4. check SHA-256
                                                                       5. Android installer
```

The app always reads this address, which follows the newest release:

```
https://github.com/<owner>/<repo>/releases/latest/download/version.json
```

Android never installs silently: the user confirms each update, and the first
time must allow **Install unknown apps** for the app.

## The update feed (`version.json`)

```json
{
  "Status": true,
  "Message": "Update available",
  "Result": {
    "VersionName": "1.2.0",
    "BuildNumber": 12,
    "DownloadUrl": "https://github.com/<owner>/<repo>/releases/download/v1.2.0/app-1.2.0.apk",
    "ReleaseNotes": "Bug fixes",
    "IsMandatory": false,
    "MinBuildNumber": 8,
    "FileSize": 51429549,
    "Sha256": "<64 hex characters>"
  }
}
```

| Field | Needed | Meaning |
|---|---|---|
| `Status` | Yes | Must be `true`, or the feed is ignored |
| `BuildNumber` | Yes | An update exists if this is higher than the installed build |
| `DownloadUrl` | Yes | Full address of the APK |
| `VersionName` | Recommended | Shown to the user |
| `Sha256` | Recommended | The download is rejected if it does not match |
| `FileSize` | Optional | Progress display; also the fallback check without `Sha256` |
| `ReleaseNotes` | Optional | "What's new" |
| `IsMandatory` | Optional | Forces this update |
| `MinBuildNumber` | Optional | Installed builds below this must update |

## Optional and mandatory updates

Both use the same APK and the same URL. Only the flags differ.

An update is **mandatory** if `IsMandatory` is `true`, or the installed build is
below `MinBuildNumber`. Otherwise it is optional.

| | Optional | Mandatory |
|---|---|---|
| Screen | Bar at the bottom; app stays usable | Full-screen "Update required" |
| Close | Yes | No |
| Download | User taps **Download** | Starts by itself |
| Offline or restart | App works as usual | Stays blocked |

**Why `MinBuildNumber`:** the feed only describes the latest release. Say build 8
was mandatory and build 9 is optional. Someone on build 7 must still be forced to
update, so build 9's feed keeps `MinBuildNumber: 8`. Raise it only when you
publish a mandatory release, and carry it forward otherwise.

To withdraw a mandatory release, set `IsMandatory` to `false` **and** lower
`MinBuildNumber` in the latest release's `version.json`.

## Add it to an app

### 1. Packages

```
flutter pub add dio crypto open_filex package_info_plus path_provider
```

### 2. Android permissions

In `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES"/>
```

### 3. Updater code

A minimal version of the check, download, verify and install steps. Add your own
screen for progress and the mandatory block.

```dart
import 'dart:convert';
import 'dart:io';

import 'package:crypto/crypto.dart';
import 'package:dio/dio.dart';
import 'package:open_filex/open_filex.dart';
import 'package:package_info_plus/package_info_plus.dart';
import 'package:path_provider/path_provider.dart';

const feedUrl =
    'https://github.com/<owner>/<repo>/releases/latest/download/version.json';

class Update {
  Update(this.build, this.version, this.url, this.sha, this.mandatory);
  final int build;
  final String version, url, sha;
  final bool mandatory;
}

/// Returns the newer release, or null if the app is up to date.
Future<Update?> checkForUpdate() async {
  final info = await PackageInfo.fromPlatform();
  final installed = int.parse(info.buildNumber);

  // A release asset is served as a file, so read it as text and decode it.
  final res = await Dio().get<String>(feedUrl,
      options: Options(responseType: ResponseType.plain));
  final body = jsonDecode(res.data!) as Map<String, dynamic>;
  if (body['Status'] != true) return null;

  final r = body['Result'] as Map<String, dynamic>;
  final build = r['BuildNumber'] as int;
  if (build <= installed) return null;

  return Update(
    build,
    r['VersionName'] as String,
    r['DownloadUrl'] as String,
    (r['Sha256'] as String).toLowerCase(),
    r['IsMandatory'] == true ||
        installed < ((r['MinBuildNumber'] as int?) ?? 0),
  );
}

/// Downloads and verifies the APK. Offer "Install" only after this returns.
Future<String> download(Update u, void Function(int, int) onProgress) async {
  final dir = await getTemporaryDirectory();
  final part = File('${dir.path}/update-${u.build}.apk.part');
  await Dio().download(u.url, part.path, onReceiveProgress: onProgress);

  final digest = await sha256.bind(part.openRead()).first;
  if (digest.toString() != u.sha) {
    await part.delete();
    throw StateError('The download was damaged. Please try again.');
  }
  return (await part.rename('${dir.path}/update-${u.build}.apk')).path;
}

/// Opens the Android installer.
Future<void> install(String path) => OpenFilex.open(path,
    type: 'application/vnd.android.package-archive');
```

For mandatory updates, also save the feed result on the phone and check it at
startup, so that going offline does not unblock the app.

### 4. Release signing

Android installs an update only if it is signed with the **same key** as the
installed app. Create one key and keep it for the life of the app.

```
keytool -genkeypair -v -keystore release.jks -alias release -keyalg RSA -keysize 4096 -validity 10000
```

Point your Gradle release build at it through an `android/key.properties` file.
**Never commit the key or its passwords**, and keep a backup: if the key is lost,
installed apps can no longer be updated.

## Publish a release

1. Raise the version in `pubspec.yaml`, for example `version: 1.2.0+12`. The
   number after `+` is the build number and must always go up.
2. Build: `flutter build apk --release`
3. Get the hash and size (PowerShell):

   ```powershell
   (Get-FileHash app-1.2.0.apk -Algorithm SHA256).Hash.ToLower()
   (Get-Item app-1.2.0.apk).Length
   ```

4. Write `version.json` with those values.
5. Upload both files in **one** command, so the release never appears without its feed:

   ```powershell
   gh release create v1.2.0 app-1.2.0.apk version.json -R <owner>/<repo> --title v1.2.0 --notes "Bug fixes" --latest
   ```

A script in the private source repository can do all five steps.

## One repository, one app

`releases/latest` means the newest release in the **whole repository**. If a
second app publishes here, its release becomes "latest" and the first app's feed
address stops working or returns the other app's update.

- **Simplest:** give each app its own release repository.
- **Sharing a repository:** keep one fixed release per app (for example the tag
  `myapp-feed`), replace its `version.json` on each release, and read
  `releases/download/myapp-feed/version.json` instead of `latest`.

  ```powershell
  gh release upload myapp-feed version.json -R <owner>/<repo> --clobber
  ```

## Troubleshooting

| Symptom | Cause |
|---|---|
| "Not Found" when checking | The latest release has no `version.json` (see above) |
| Always "up to date" | The feed's `BuildNumber` is not higher than the installed build |
| Download fails | `DownloadUrl` is wrong; it must include the owner and repo |
| "The download was damaged" | `Sha256` does not match the uploaded APK |
| "App not installed" | Signed with a different key, or a lower build number |
| Install does nothing | "Install unknown apps" is not allowed for the app |
| Raw file shows old content | `raw.githubusercontent.com` caches for about 5 minutes; use release assets |
