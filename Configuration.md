⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "SmartHQ",
   "credentials": {
      "username": "your-smarthq-email",
      "password": "your-smarthq-password"
   },
   "platform": "SmartHQ"
}
```

- ⚠️ The `"platform": "SmartHQ"` line **must not** be changed
- Use the same credentials as the SmartHQ mobile app. Appliances must already be connected in the app for the plugin to find them.

## Credentials (`credentials`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `username` | `string` | - | Username |
| `password` | `string` | - | Password |
| `notice` | `string` | `Keep your username and password a secret!` | Notice |

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the Meater service. |
| `updateRate` | `number` | - | How frequently in seconds that HomeKit accessories are updated |
| `homekitControllerNotificationsSecret` | `string` | `` | Homekit Controller Notifications Secret |
| `logging` | `string` | `` | Logging Setting |
| `region` | `string` | `` | The region of your SmartHQ account. Leave as default unless the login page resolves to the wrong region (for example a US account behind European DNS). |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `configDeviceName` | `string` | - | This is the name that will be used to identify the device in HomeKit. |
| `applianceId` | `string` | - | This is devices unique applicationId. |
| `hide_device` | `boolean` | `false` | If enabled, the device will not be added to HomeKit. |
| `useMatter` | `boolean` | `false` | If enabled, the device will use Matter for HomeKit integration (if supported). |
| `matterOnly` | `boolean` | `false` | If enabled, the device will NOT fall back to HAP when Matter is unavailable. The accessory will not be published if Matter support is missing. |
| `keurig` | `boolean` | - | Enable HomeKit services for the built-in Keurig K-Cup brewer on refrigerators that have one (e.g. PYE22PYNHFS). Leave unset to auto-detect from the appliance. Set false to disable even on supported models. Set true to force-enable if auto-detect misfires. |
| `keurigOnly` | `boolean` | - | On a refrigerator with a built-in Keurig, skip the main Refrigerator HomeKit accessory and publish only the Keurig sub-accessory. Useful if you only care about the coffee maker and want to declutter Apple Home. |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the SmartHQ service. |
| `logging` | `string` | `` | Device Logging Override Setting |
| `defaultOperationMode` | `string` | `cool` | The SmartHQ mode applied when the air conditioner service is switched on in HomeKit. Only applies to air conditioners. |
| `createSeparateFanService` | `boolean` | `false` | If enabled, a separate fan service is exposed for fan-speed control (0% = auto, 1-33% = low, 34-66% = medium, 67-100% = high). Only applies to air conditioners. |
| `showDryModeSwitch` | `boolean` | `true` | If disabled, the dry mode switch is not exposed in HomeKit. Only applies to air conditioners. |
| `showHeatMode` | `boolean` | `true` | If disabled, heat is removed from the HomeKit mode selector and the heat mode switch is not exposed. Turn this off for cooling-only models. Only applies to air conditioners. |
| `showModeSwitches` | `boolean` | `true` | If disabled, the individual mode switches (cool, heat, fan only, dry, energy saver) are hidden for a minimal tile. Note: heat and cool stay available in the HomeKit mode selector, but Apple's selector cannot hold the other modes — those would then only be reachable from the SmartHQ app. Only applies to air conditioners. |
| `showRunningSwitch` | `boolean` | `false` | Washers and dryers only: expose a read-only switch that shows whether the machine is running. |
| `showFilterBattery` | `boolean` | `false` | Water filters only: expose the filter life percentage as a battery, so it is visible at a glance in HomeKit with a low warning at 10%. |
