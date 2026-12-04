# Contributing

This repository is the GameAnalytics SDK for GameMaker. It ships as three resources inside the sample project: the `GameAnalyticsExt` extension, the `GameAnalytics` script and the `obj_gameanalytics` object. Games copy them into their own project, or install them from a release.

## Where development happens

Development happens in this repository. Open a pull request against `master`. The SDK team reviews it, CI builds the desktop libraries, and an accepted change ships in the next release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the SDK version
- the platforms and OS versions
- the GameMaker version
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

### The files

| What | Where |
| --- | --- |
| GML wrapper, the public API | `sample/scripts/GameAnalytics/GameAnalytics.gml`: snake_case functions prefixed `ga_`, constants `GA_*`, custom fields as a JSON string |
| Extension declarations | `sample/extensions/GameAnalyticsExt/GameAnalyticsExt.yy`, one declaration per platform, suffixed `_android`, `_ios`, `_html`, `_windows`, `_mac`, `_linux` |
| Desktop | `sample/extensions/GameAnalyticsExt/DesktopSource/GameAnalyticsGM.cpp` and `GameAnalyticsHttpGM.cpp` |
| Android | `sample/extensions/GameAnalyticsExt/AndroidSource/Java/GameAnalyticsExt.java` |
| iOS | `sample/extensions/GameAnalyticsExt/iOSSource/GameAnalyticsExt.mm` |
| HTML5 | `sample/extensions/GameAnalyticsExt/GameAnalyticsExt.js` |
| HTTP bridge object | `sample/objects/obj_gameanalytics/` |
| Sample | `sample/sample.yyp`. Every line it logs starts with `[GA Sample]` |
| Version | `GameAnalyticsExt.yy` (`extensionVersion`) and `GameAnalytics.gml` (the `"gamemaker <version>"` string in `ga_initialize`), plus the top entry of `CHANGELOG.md` |
| Core SDK pins | `dependencies.json`. Desktop: the C++ SDK, built by CI into the vendored `GameAnalytics.dll`, `libGameAnalytics.dylib` and `libGameAnalytics.so`. Android: the `androidcodeinjection` string in `GameAnalyticsExt.yy`. iOS: `iOSSource/GameAnalyticsSDK/libGameAnalytics.a`. HTML5: the vendored `GameAnalytics.js` |
| Docs | `README.md`, `CHANGELOG.md`, and the [GameMaker SDK page](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/game-engine-sdks/gamemaker) |

A new public function is a GML function in `GameAnalytics.gml`, a declaration per platform in `GameAnalyticsExt.yy`, and an implementation on every platform. The README's "Platform support" table lists the no-ops: ad events are not on desktop, and `ga_set_error_reporting` and `ga_get_user_id` are desktop only.

### Commands

```
python3 download_externals.py        # fetch the pinned C++ SDK source and the JavaScript SDK
sample/extensions/GameAnalyticsExt/DesktopSource/build_macos.sh      # or build_linux.sh, build_windows.bat; needs CMake and a compiler
python3 fetch_desktop_binaries.py    # collect the libraries CI built
```

There are no unit tests. CI (`.github/workflows/desktop-binaries.yml`) builds the three desktop libraries and checks each one exports everything in `.github/workflows/required-exports.txt`. Nothing runs for Android, iOS, HTML5 or GML, so open the sample in GameMaker and run it on every platform your change touches.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in the core SDK of every platform you wire them to. Keep the arguments' meaning and order.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platforms for a newer release too. Look releases up, never work from memory.
- Bump the version in every location listed above, and search for the old string.
- Configuration functions take effect when called before initialize.
- Callbacks complete exactly once. Bad input never crashes the game: missing or wrong-typed arguments fall back to the same defaults on every platform.
- Tests come from the GameAnalytics API, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: no tests, fixtures or harness in the extension, and no new runtime dependency.
- No secrets. Never commit game keys, secret keys or signing material.
- Docs, sample and tests change in the same pull request as the API.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- `GameAnalyticsExt.yy` is managed by the GameMaker IDE and has trailing commas. Change it in the IDE where possible, and never rewrite it with a JSON tool.
- Every function that reaches the native side needs a declaration in `GameAnalyticsExt.yy` for each platform. GameMaker resolves extension functions lazily, so a missing one only fails when called.
- Every desktop entry point is listed in `.github/workflows/required-exports.txt` and exported in `GameAnalyticsGM.cpp`.
- Event calls with many arguments reach the desktop library as one JSON string, because GameMaker allows at most four arguments once a string is among them. Keep that shape.
- The desktop, iOS and HTML5 core SDK files listed above are replaced only through `dependencies.json`, CI and the scripts, never by hand.
- In `dependencies.json`, a `ref` for the C++ SDK wins over `version`. Change both together.
- `GameAnalyticsHttpGM.cpp` is the desktop HTTP client. Do not add internal C++ SDK includes or body changes to it. Raise needs with the C++ SDK owners.
- GML strings cannot hold NUL bytes, so any body that goes through `http_request` stays plain text.
- `obj_gameanalytics` keeps its Step, Async HTTP and Game End events, and `ga_http_pump`, `ga_http_handle_async` and `ga_http_abort` stay public and safe to call.

### The pull request

One change per pull request, with the code, sample, docs and changelog entry on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the commands you ran and the platforms you ran the sample on, with the results
- anything you could not verify, and why

## The core SDKs are off limits

This SDK is built on four core SDKs: the [C++ SDK](https://github.com/GameAnalytics/gameanalytics-sdk-cpp) on desktop, the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID), the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS) and the [JavaScript SDK](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT) on HTML5. Their binaries and source copies in this repository are never edited, and nothing new here may use a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.
