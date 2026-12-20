# How To Build Volume Control Center

HarmonyOS smart watch sample that turns system volume into a round dashboard. An `ArcList` shows one card per stream (Media, Call, Ringtone, Notify, Alarm) with a level ring, plus a Monitor Mode card. The crown or a vertical pan scrolls the list; selecting a card enters adjustment mode, where the crown, plus/minus buttons or a pan change the level by one raw step, and the platform `AVVolumePanel` appears as a transient overlay. Cards stay in sync through `streamVolumeChange`/`volumeChange` listeners and a refresh timer. Monitor Mode starts a hardware `AudioLoopback` (microphone to output) on devices that support it, with its own 0 to 100 volume in 5 % steps. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with `ArcList`/`ArcListItem` and `digitalCrownSensitivity` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Audio Kit (`audio` volume manager, volume group manager, stream manager, `AudioLoopback`; `AVVolumePanel`), Ability Kit (`abilityAccessCtrl`), ArkUI |
| Permissions | `ohos.permission.MICROPHONE` (requested at runtime before Monitor Mode), `ohos.permission.ACCESS_NOTIFICATION_POLICY` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 series (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Dashboard: initialization, `ArcList`, crown/pan/button handlers, adjust mode, panel and sync timers, cleanup in `aboutToDisappear` |
| `entry/src/main/ets/components/VolumeCard.ets`, `VolumeRing.ets` | Stream card and circular level ring |
| `entry/src/main/ets/components/MonitorModeCard.ets` | Loopback card (support, status, monitor volume) |
| `entry/src/main/ets/components/SystemVolumePanelHost.ets` | Shows `AVVolumePanel` at a fixed position while adjusting |
| `entry/src/main/ets/services/AudioBootstrapService.ets` | Shared `AudioManager` and `AudioVolumeManager` |
| `entry/src/main/ets/services/VolumeStateService.ets` | Loads stream levels, subscribes/unsubscribes volume events |
| `entry/src/main/ets/services/VolumeGroupService.ets` | Default volume group reads (`getMin/Max/Volume`, `isMute`) and the setter (`AudioManager.setVolume` with the stream's `fallbackVolumeType`) |
| `entry/src/main/ets/services/CrownInputController.ets` | Index wrap-around and step math (1 level, 5 % for monitor) |
| `entry/src/main/ets/services/LoopbackMonitorService.ets` | `isAudioLoopbackSupported(HARDWARE)`, permission, create/enable/volume/status listener/release |
| `entry/src/main/ets/model/VolumeStreamModel.ets` | Stream definitions (`streamUsage`, `fallbackVolumeType`, display order) and level model |
| `entry/src/main/ets/model/VolumeDashboardState.ets`, `LoopbackMonitorState.ets` | UI state |
| `entry/src/main/ets/common/Logger.ets`, `PermissionHelper.ets`, `VolumeMath.ets` | HiLog wrapper, runtime permission request, clamp and percentage |

## Before it runs

- Volume setting goes through `AudioManager.setVolume`; depending on firmware some streams may reject it. Failures are logged and the card keeps the platform value.
- Monitor Mode needs hardware loopback support; on unsupported devices and the emulator the card reports it as unavailable. Use headphones when testing to avoid feedback.
- The emulator runs the UI flow only; real volume changes need a watch.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Every `on(...)` volume or loopback listener needs a matching `off(...)`/`release()` in `aboutToDisappear`; timers are cleared there too.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
