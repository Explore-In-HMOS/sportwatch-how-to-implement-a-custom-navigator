# How To Implement a Custom Navigator

SportWatch codelab with a small stack-based router, `customRouter`, built on `router.replace` from `@system.router`. It adds push, pop with a return value, replace and reset. Four demo pages use it: Home, Detail, Editor (returns a value to Detail) and Load Test (pushes copies of itself and shows the stack size). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.1.0(23) target, 5.1.1(19) compatible (`build-profile.json5`) |
| System modules | `@system.router` (`replace` only), `@system.file` (used only in file stack mode) |
| Permissions | None |
| Tested on | SportWatch devices listed in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/common/customRouter.js` | The router: param store, file store and the public API |
| `entry/src/main/js/MainAbility/common/fileUtils.js` | Blocking text read and write in `internal://app/` |
| `entry/src/main/js/MainAbility/pages/index/` | Home, the root page |
| `entry/src/main/js/MainAbility/pages/detail/` | Push, replace, back; shows the returned value |
| `entry/src/main/js/MainAbility/pages/editor/` | Returns `{ value: 'Saved!' }` with `pop` |
| `entry/src/main/js/MainAbility/pages/loadtest/` | Depth and size test with about 100 characters of params per page |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the router works

| Call | Effect |
|---|---|
| `page(config)` | Wraps the page export: adds the transport keys to `data`, restores the stack, calls `onInit(params, result)` |
| `push(uri, params)`, `pushReplace(uri, params)` | Add a page, or replace the current one |
| `pop(result)` | Go back; returns `false` at the root |
| `reset(uri, params)` | Clear the history |
| `length()`, `canPop()`, `stackSize()` | Stack state |

- Every navigation is a `router.replace`. The old page is destroyed; `pop` creates the previous page again from its original params, so its local state is lost.
- The stack travels as JSON in the reserved param `__navStack`, the pop result in `__navResult`. Lite JS copies a param to the page only if `data` has a field with that name, which is why every page must be wrapped with `page()`.
- `USE_FILE_STACK` (default `false`) in `customRouter.js` stores one `navstack_<n>.json` file per entry and passes only the depth. Use it for deep stacks or large params.
- `ROOT_URI` must be the entry page (`pages/index/index`).
- `navigating` blocks double taps and is cleared by the next page's `onInit`. If `replace` targets a page that does not exist, navigation stays blocked.
- Params and results must be JSON-serializable.
- `fileUtils.js` waits in a loop for the file callbacks. It relies on the SportWatch runtime calling them synchronously; do not reuse it on other platforms.
- `getParams` and `getResult` are internal: they are not exported, although the README lists them.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch). Use a physical watch for Load Test: memory limits differ from the emulator.

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. Imports are `@system.router` and `@system.file`.
- Every page must be listed in `module.js[].pages` of `config.json`; the route is that exact string, including case.
- In pages, navigate only through `customRouter`; a direct `router.replace` loses the stack.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
