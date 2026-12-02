# Swift Package Manager support — migration plan

Status: **not started**. Written 2026-09-11 against Flutter 3.47.2, `bccm_player` 2.0.0.
Re-verified 2026-12-02 against `bccm_player` 2.2.1 — the cast SDK finding in §1 has
changed, and §2 gained a cost it didn't have in September.

Reference: [Flutter — Swift Package Manager for plugin authors](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-plugin-authors)

## Why / when

Nothing is broken today: with no `Package.swift`, Flutter falls back to CocoaPods
even for apps that have SPM enabled.

The CocoaPods trunk went read-only on **2026-12-02**, but that is not a flag day
for us — nothing in this plugin's native chain resolves through trunk (cast comes
from Google's CDN, NPAW from `bitbucket.org` + `artifact.plugin.npaw.com`). Reads
still work, so the CocoaPods path keeps building. The real forcing function is a
future Flutter release dropping CocoaPods, which is undated. Until then Flutter
requires plugins to support **both** integrations in parallel.

Mechanically the migration is "move `ios/Classes/` into
`ios/bccm_player/Sources/bccm_player/` and add a `Package.swift`". Two things
make it more than that for this plugin: SPM forbids mixed ObjC/Swift targets
(we have 7 ObjC files), and every SPM distribution of the Google Cast SDK raises
our deployment target.

iOS only — there is no `macos/` directory in this plugin.

## 1. Native dependencies — resolve before touching any files

Current graph (`example/ios/Podfile.lock`):

```
bccm_player → google-cast-sdk 4.8.3 → Protobuf ~>3.13
            → NpawPluginPkg 7.3.6   → GCDWebServer 3.5.9
```

| Dep                              | SPM status                                                                                                                                                                                | Path forward                                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `google-cast-sdk`                | **Google now ships an official SPM package** — [`googlecast/google-cast-ios-sdk`](https://github.com/googlecast/google-cast-ios-sdk), tags 4.8.4 and 4.8.6 only (we pin 4.8.3 on the pod) | See "Deployment target" — the official package is **iOS 16+**, the community wrappers are iOS 15+ |
| `Protobuf`                       | n/a                                                                                                                                                                                       | Disappears — only a transitive dep of the cast _pod_; the xcframework doesn't need it             |
| `NpawPluginPkg` + `GCDWebServer` | **Ships a real SPM package** at `https://bitbucket.org/npaw/plugin-ios.git`                                                                                                               | Depend on it directly — see below                                                                 |

**NPAW is not a blocker** (verified 2026-09-11, re-verified 2026-12-02, both times
anonymously with an isolated `HOME`, so no cached credentials were in play):

- `bitbucket.org/npaw/plugin-ios.git` clones anonymously and **7.3.6 — the exact
  version we pin — has a `Package.swift`** (confirmed again by
  `git show 7.3.6:Package.swift`). **No NPAW version bump is required.** Latest
  upstream is 7.3.44 if we ever want it.
- That manifest declares no external dependencies. `GCDWebServer` is vendored
  as one of its own binary targets, so it stops being a separate dependency.
- Its binary targets point at `artifact.plugin.npaw.com`, which serves
  anonymously (HTTP 200).
- Products: `NpawPlugin`, `NpawPlugin-Static`, plus Balancer/P2P variants.
  `NpawPlugin` is the direct equivalent of today's `NpawPluginPkg` pod.
- Platforms: iOS 13+, so it does not constrain our deployment target.

The CocoaPods spec repo (`bitbucket.org/npaw/plugin-ios-cocoapods.git`,
referenced by `source` in `example/ios/Podfile`) is public too — nothing in this
plugin's iOS dependency chain needs credentials.

That leaves the cast SDK as the only dependency question, and it has a working
answer rather than an open one.

### Deployment target — the one decision with user-visible fallout

`ios/bccm_player.podspec` says `13.0`; `example/ios/Podfile`, the main app and
kids are all on `15.0`. Flutter requires the podspec and `Package.swift` floors to
match, so the podspec moves up no matter which cast package we pick — that alone
drops iOS 13/14 for pub.dev consumers.

The cast choice then sets the app floor:

| Package                                                                                          | Cast version  | Floor      | Trade                                                           |
| ------------------------------------------------------------------------------------------------ | ------------- | ---------- | --------------------------------------------------------------- |
| [`googlecast/google-cast-ios-sdk`](https://github.com/googlecast/google-cast-ios-sdk) (official) | 4.8.4 / 4.8.6 | **iOS 16** | First-party and maintained, but drops iPhone 7 / 6s / SE1 users |
| [`castlabs/google-cast-spm`](https://github.com/castlabs/google-cast-spm)                        | 4.8.4         | iOS 15     | Keeps today's floor; third-party, single tag                    |
| [`SRGSSR/google-cast-sdk`](https://github.com/SRGSSR/google-cast-sdk)                            | 4.8.4         | iOS 15     | Same; their 4.8.6 moved to iOS 16 as well                       |

Staying on 15 means pinning a community wrapper at 4.8.4 and tracking it
ourselves. Both wrappers raising (or being stuck below) 4.8.6 tracks Google's own
floor moving, so iOS 16 is where this ends up eventually either way — the only
question is whether we take it now or at the next cast upgrade.

Both products of the official package are also **dynamic** xcframeworks (embedded
and signed into the host app) where today's pod is static (`s.static_framework =
true`). The static product needs `-ObjC -lc++` plus manually added resource
bundles, which we can't skip: `Views/CastButtonView.swift` uses `GCKUICastButton`
and `Utils/CastSetup.swift` uses `GCKUIStyle`. NPAW has the same split
(`NpawPlugin` vs `NpawPlugin-Static`).

## 2. Split out the Objective-C

SPM targets are single-language. Current ObjC files in `ios/Classes/`:

- `Pigeon/PlaybackPlatformApi.{h,m}` (~2270 lines, generated)
- `Pigeon/ChromecastPigeon.{h,m}` (~366 lines, generated)
- `BccmPlayerPlugin.{h,m}` + `bccm_player.h` (registration shim)

### Option A — convert the remaining pigeon output to Swift (recommended)

`Pigeon/DownloaderApi.swift` already uses `swiftOut`; switch
`pigeons/playback_platform_pigeon.dart` and `pigeons/chromecast_pigeon.dart` too.
Deletes ~2,600 lines of generated ObjC, but changes call sites across
`PlaybackApiImpl`, `Players/AVQueuePlayerController`, `Players/CastPlayerController`
and `Players/PlayerController`:

- the `…Box` nullable-enum wrappers vanish
- `SetUpPlaybackPlatformPigeon(messenger, api)` → `PlaybackPlatformPigeonSetup.setUp(binaryMessenger:api:)`
- async handlers become `Result`-based

Mechanical but broad. Bigger diff, better end state.

**Cost this plan didn't have in September:** `example/ios/RunnerTests` now pins
the generated ObjC codecs directly — `PigeonCodecTests`, `PigeonConformanceTests`
and `PigeonEnumOrdinalTests` assert type identifiers and enum ordinals against the
ObjC output. Converting to `swiftOut` invalidates them; they have to be rewritten
against the Swift codecs, not just recompiled.

### Option B — two SPM targets (the `sentry_flutter` approach)

- `bccm_player_objc` — pigeon ObjC, public headers under
  `Sources/bccm_player_objc/include/bccm_player_objc/`, pigeon gets
  `headerIncludePath`
- `bccm_player` — Swift, depends on the above

Smaller diff, but every Swift file touching pigeon types needs
`import bccm_player_objc`, and we keep a two-module layout forever.

### Required either way

Delete `BccmPlayerPlugin.h`, `BccmPlayerPlugin.m` and `bccm_player.h`, and rename
`SwiftBccmPlayerPlugin` → `BccmPlayerPlugin` (public, `@objc`). The `pluginClass`
from `pubspec.yaml` must resolve inside the `bccm_player` module, and the ObjC
shim can't live in the Swift target.

## 3. File moves and manifests

```
ios/
├── bccm_player/
│   ├── Package.swift
│   └── Sources/bccm_player/     ← everything from ios/Classes/
└── bccm_player.podspec          ← stays, repointed at the new paths
```

`Package.swift` — Flutter 3.47 uses the `FlutterFramework` local package, not the
older `Flutter` one:

```swift
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "bccm_player",
    platforms: [.iOS("15.0")],   // "16.0" if we take the official cast package
    products: [.library(name: "bccm-player", targets: ["bccm_player"])],  // note the hyphen
    dependencies: [
        .package(name: "FlutterFramework", path: "../FlutterFramework"),
        // iOS 15 route. Official alternative, iOS 16:
        //   .package(url: "https://github.com/googlecast/google-cast-ios-sdk", from: "4.8.4")
        //   → .product(name: "GoogleCastDynamic", package: "google-cast-ios-sdk")
        .package(url: "https://github.com/castlabs/google-cast-spm", from: "4.8.4"),
        .package(url: "https://bitbucket.org/npaw/plugin-ios.git", from: "7.3.6"),
    ],
    targets: [
        .target(name: "bccm_player", dependencies: [
            .product(name: "FlutterFramework", package: "FlutterFramework"),
            .product(name: "GoogleCastDynamic", package: "google-cast-spm"),
            .product(name: "NpawPlugin", package: "plugin-ios"),
        ])
    ]
)
```

Product names differ per cast package — check the chosen one's manifest rather
than copying the line above.

Podspec changes for dual support:

- `s.source_files = 'bccm_player/Sources/bccm_player/**/*.swift'`
- drop `EXCLUDED_ARCHS[sdk=iphonesimulator*] => i386` (no SPM equivalent, no longer needed)
- keep the pod dependencies
- fix the `flutter create` placeholder metadata while we're in there — `summary`,
  `description`, `homepage`, `author` and `version` are all still defaults

## 4. Housekeeping

- update the three `pigeons/*.dart` output paths and the `pigeons` target in the `Makefile`
- add `.build/` and `.swiftpm/` to `ios/.gitignore` (and `!.gitkeep` if option B's
  `include/` dir is used)
- `ios/Assets/Group.png` is referenced by nothing and isn't shipped by the podspec — delete it
- consider adding `PrivacyInfo.xcprivacy` (`.process(...)` in `Package.swift`,
  `s.resource_bundles` in the podspec) since resources are being touched anyway
- host-app `cast_app_id` in `Info.plist` is unaffected (`Utils/CastSetup.swift`)

## 5. Example app

- `example/ios/Runner.xcodeproj/project.pbxproj` **already carries this reference**
  (`name = bccm_player; path = ../../ios/bccm_player`), alongside
  `FlutterFramework` and `FlutterGeneratedPluginSwiftPackage` — it dangles until
  the directory exists. If it needs redoing: add `ios/bccm_player` to
  `example/ios/Runner.xcworkspace` as a local package ("Reference files in
  place"), then hand-edit `project.pbxproj` to convert the absolute path to
  `path = ../../ios/bccm_player; sourceTree = "<group>"`
- `example/ios/RunnerTests` reaches the plugin with `@testable import bccm_player`,
  which works only because of the `ENABLE_TESTABILITY` hook in the `post_install`
  block of `example/ios/Podfile`. There is no Podfile hook on the SPM path — this
  has to be re-solved for the local package target, or `make ios-test` only runs
  in the CocoaPods configuration
- for the SPM path, `pod 'NpawPluginPkg'` and the
  `source 'http://bitbucket.org/npaw/plugin-ios-cocoapods.git'` line come out of
  the Podfile

## 6. Validation

Both paths must stay green — consumers will be on a mix for a while.

```bash
flutter config --no-enable-swift-package-manager
(cd example && flutter run)
pod lib lint ios/bccm_player.podspec --configuration=Debug --skip-tests --use-modular-headers

flutter config --enable-swift-package-manager
(cd example && flutter run)   # verify "Package Dependencies" appears in Xcode's navigator
```

`.github/workflows/test.yml` runs on `ubuntu-latest` and only does
`flutter analyze` / `flutter test`, so it cannot catch iOS build breakage in
either mode. Adding a macOS job that builds the example app both ways — and runs
`make ios-test` — is worth doing as part of this. Every host it needs
(`bitbucket.org/npaw/*`, `artifact.plugin.npaw.com`, CocoaPods trunk) serves
anonymously, so no CI secrets are required.

## 7. Downstream consequences

`bccm_player` is published, so some of this lands on strangers:

- **Breaking native surface.** `BccmPlayerPlugin.h`, `BccmPlayerPlugin.m` and
  `bccm_player.h` are deleted and `SwiftBccmPlayerPlugin` is renamed (§2). Flutter
  registrants are fine — `GeneratedPluginRegistrant.m` falls through from its
  `#if __has_include(<bccm_player/BccmPlayerPlugin.h>)` branch to
  `@import bccm_player;` — but anyone importing those headers directly breaks.
  Needs a version bump and a CHANGELOG entry calling out the header removal and
  the new iOS floor.
- **Both our apps migrate separately.** `ios/Podfile` and `kids/ios/Podfile` are
  distinct Flutter projects, each pinned to `platform :ios, '15.0'` and each
  carrying the `source 'http://bitbucket.org/npaw/plugin-ios-cocoapods.git'` line
  that comes out on the SPM path.
- **CI gains a second iOS matrix, not a replacement for the first.** Both paths
  have to stay green for as long as dual support lasts.
- **New build-time hosts** for SPM binary target resolution: `dl.google.com`
  (or the wrapper's GitHub releases) and `artifact.plugin.npaw.com`. All
  anonymous. In exchange, SPM pins checksums, which the pods do not.
