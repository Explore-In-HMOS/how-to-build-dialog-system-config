# How to Build Dialog System Config

HarmonyOS smart watch codelab for confirmation dialogs in a settings screen. A list of settings (Wi-Fi, Bluetooth, Brightness, Do Not Disturb, Factory Reset) is rendered with `Repeat`; tapping a normal row opens `promptAction.showDialog` with two short buttons and applies the On/Off change only when confirmed, while Factory Reset opens a full-screen `InterstitialDialogAction` (tap the body to confirm, the close button to cancel). The page also shows the system color mode from the built-in `colorMode` environment variable. All settings are local demo state; nothing changes on the device. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page (V1 state: `@State`, `@StorageProp`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor `modelVersion` 6.1.1 |
| Kits | ArkUI (`PromptAction`, `InterstitialDialogAction`, `Repeat`, `Environment`), Basic Services Kit (`BusinessError`), Ability Kit, Core File Kit (backup template) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Settings list, result line, color mode line, row click handling |
| `entry/src/main/ets/helpers/DialogHelper.ets` | `openConfirm` (`showDialog`, buttons "No" and the next value) and `openInterstitial` (`InterstitialDialogAction`) |
| `entry/src/main/ets/helpers/SettingsHelper.ets` | `createDefaultSettings`, `toggleSettingValue`, `applySetting` (returns a new array) |
| `entry/src/main/ets/models/SettingItem.ets` | Immutable `SettingItem` (`name`, `value`, `destructive`) |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Registers `Environment.envProp('colorMode')` and `('languageCode')` in `onCreate` |
| `entry/src/main/resources/base/element/color.json`, `dark/element/color.json` | Light and dark palettes used by `$r('app.color.*')` |

There are no test folders in this repo.

## Gotchas

- `Repeat` keys are `name:value`, and `applySetting` replaces the element with a new `SettingItem`; mutating an item in place would not re-render the row.
- `@StorageProp('colorMode')` only updates because `EntryAbility` registers it with `Environment.envProp` first. `languageCode` is registered and bound but not shown (it did not populate on the test watch, per README).
- Long `showDialog` button texts truncate on the round screen; keep them to a word.
- `toggleSettingValue` only flips On/Off, so confirming the Brightness row ("Auto") reports "applied" but the value stays "Auto".
- `contentEndOffset(40)` keeps the last row above the round screen's bottom edge.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (hvigor `modelVersion` 6.1.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
