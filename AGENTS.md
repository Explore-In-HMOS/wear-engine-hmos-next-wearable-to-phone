# Wear Engine: Watch to Phone Messaging and File Transfer

HarmonyOS smart watch app that sends text messages and files to a companion Android phone app and receives them back over Wear Engine P2P. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Wear Engine (`@kit.WearEngine`), Core File Kit for file I/O |
| Tested on | Huawei Watch 5 |
| Bundle name | `com.hmosdemos.wearable.wear_engine_hmos_next_wearable_to_phone` (`AppScope/app.json5`) |

## Layout

The module folder is `application/`, not `entry/`.

| Path | Role |
|---|---|
| `application/src/main/ets/services/WearEngineService.ets` | All Wear Engine calls: connected device lookup, remote app check, receiver registration, `sendMessage`, `sendFile` |
| `application/src/main/ets/pages/Index.ets` | Single screen: send buttons, received message and file log |
| `application/src/main/ets/hiwearmainability/HiWearMainAbility.ets` | UIAbility entry point |
| `application/src/main/module.json5` | Device type and Wear Engine metadata (`wearEngineRemoteAppNameList`, `wearEngineAwaitRegisterReceiver`) |
| `application/src/main/resources/resfile/test.txt` | File sent by the "send file" action |

## Before it runs

The phone side is a separate Android app built with the Wear Engine phone SDK, for example [wear-engine-mobile-to-watch](https://github.com/Explore-In-HMOS/wear-engine-mobile-to-watch). Both sides must name each other:

| Placeholder | File | Value |
|---|---|---|
| `YOUR_MOBILE_PACKAGE_NAME` | `WearEngineService.ets` and `module.json5` (`wearEngineRemoteAppNameList`) | Android package name of the phone app |
| `YOUR_MOBILE_FINGERPRINT` | `WearEngineService.ets` | SHA-256 signing fingerprint of the phone app |

The app also needs Wear Engine service approval for your developer account: [Applying for Wear Engine Service](https://developer.huawei.com/consumer/en/doc/connectivity-Guides/applying-wearengine-0000001050777982).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. The Previewer and emulator have no Wear Engine. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`), real package names or fingerprints; keep the placeholders.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
