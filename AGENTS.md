# How to Read Raw files

HarmonyOS smart watch codelab for reading files bundled in `resources/rawfile`: four buttons read three JSON files (users, products, posts) and one MP3 through the resource manager and show the result on screen (item count for the JSON files, byte length from the raw file descriptor for the MP3). It contrasts two ways of decoding bytes to text: a per-byte `String.fromCharCode` loop and `util.TextDecoder`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Localization Kit through `Context.resourceManager` (`getRawFileContent`, `getRawFd`), ArkTS (`util.TextDecoder`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Four buttons and a result text in a `Scroll` |
| `entry/src/main/ets/common/RawFileManager.ets` | Singleton holding the UI context; `readRawFileDeprecated` (json1, `fromCharCode` decode), `readRawFile2`/`readRawFile3` (json2/json3, `TextDecoder`), `readRawFile4` (`getRawFd` for the MP3) |
| `entry/src/main/ets/models/` | `Users`/`User`, `ProductsData`/`Product`, `PostsData`/`Post` interfaces for the JSON files |
| `entry/src/main/ets/common/Constants.ets` | Percentage size constants (`ConstantUI`) |
| `entry/src/main/resources/rawfile/` | `json1.json` (`users`), `json2.json` (`products`), `json3.json` (`posts`), `audio_file.mp3` |

## Raw file notes

- Raw file names are passed relative to `rawfile/`; a new file must sit there and match the name in `Index.ets`.
- The `fromCharCode` path only decodes ASCII correctly; use `util.TextDecoder` (as in `readRawFile2`) for UTF-8 text.
- `getRawFd` opens a descriptor (`fd`, `offset`, `length`); pair it with `resourceManager.closeRawFd(filename)` when done. The sample currently does not close it.
- Each JSON file must keep the top-level key its interface expects (`users`, `products`, `posts`).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
