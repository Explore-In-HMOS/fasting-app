# Fasting App

HarmonyOS smart watch app for intermittent fasting: pick a 16/8, 18/6 or 20/4 plan, start, stop or reset the fast, watch a live countdown with motivational tips, count glasses of water against a daily goal, get a notification one hour before the fast ends and optional hourly water reminders, and see totals (completed fasts, hours fasted). A Sun/Dark button switches the in-app color scheme. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page that swaps child components by a `currentPage` state |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`@ohos.data.preferences`), Notification Kit (`@ohos.notificationManager`), Crypto Architecture Kit (random tips), Ability Kit, Core File Kit (backup extension) |
| Permissions | None declared |
| Bundle | `com.hmosdemos.wearable.fasting` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Only routed page: splash text, theme toggle, holds all state and switches between the three views |
| `entry/src/main/ets/pages/PlanSelectionPage.ets` | Plan buttons, current plan card, Continue, Clear All, View Stats |
| `entry/src/main/ets/pages/PlanDetailPage.ets` | Start/End times, remaining time, Start/Stop, Reset, Show Tip, water counter and daily goal |
| `entry/src/main/ets/pages/StatsPage.ets` | Completed fasts and total hours |
| `entry/src/main/ets/common/FastingService.ets` | Timer, plan change and water reminder dialogs, notifications, persistence (`FastingVm` interface) |
| `entry/src/main/resources/base/profile/main_pages.json` | Lists `pages/Index` only |

## How the timer works

- `FastingService` mutates the `Index` component directly through the `FastingVm` interface; the child views get values and callbacks as props.
- State is saved in the preferences file `fasting-app` (`fastingStart`, `fastingEnd`, `isFastingActive`, water fields, totals, `darkMode`) and reloaded in `aboutToAppear`; an expired active fast is counted as completed on the next launch.
- The 1-second `setInterval` updates the countdown and fires both notifications. It only runs while the page is alive: there is no background task or reminder agent, so reminders do not arrive when the app is closed.
- Notifications are published with `notificationManager.publish` (ids 1001 and 1101); the app never calls `requestEnableNotification`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.0 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep plan names (`16/8`, `18/6`, `20/4`) in sync between `PlanSelectionPage.ets` and `FastingService.getHoursFromPlan`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
