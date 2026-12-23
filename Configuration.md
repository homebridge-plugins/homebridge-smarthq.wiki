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
| `mfaCode` | `string` | - | Only needed if your SmartHQ account has two-factor authentication (2FA) turned on. When login fails asking for a code, check your email or phone for the code, enter it here, then restart Homebridge. After one successful login the plugin saves a token and this box can be left empty. |
| `notice` | `string` | `Keep your username and password a secret!` | Notice |

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the Meater service. |
| `homekitControllerNotificationsSecret` | `string` | `` | Homekit Controller Notifications Secret |
| `logging` | `string` | `` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard. |
| `region` | `string` | `` | The region of your SmartHQ account. Leave as default unless the login page resolves to the wrong region (for example a US account behind European DNS). |
| `allowInvalidCharacters` | `boolean` | `false` | Keep accessory names exactly as the provider reports them. Without this, characters HomeKit does not accept are stripped out and the change is reported in the log. |
| `energyCostPerKwh` | `number` | - | What you pay per kWh, used for the estimated cost on the Energy dashboard. Leave blank to hide costs. |
| `energyCurrency` | `string` | - | Shown before costs on the Energy dashboard, e.g. $, £ or €. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `configDeviceName` | `string` | - | This is the name that will be used to identify the device in HomeKit. |
| `applianceId` | `string` | - | This is devices unique applicationId. |
| `serialNumber` | `string` | - | Optional. The serial number shown on the appliance's own label. SmartHQ does not hold a serial number for every appliance, and HomeKit shows 'Unknown' when it does not. The plugin asks the appliance itself first, so only fill this in if HomeKit still shows 'Unknown'. |
| `hide_device` | `boolean` | `false` | If enabled, the device will not be added to HomeKit. |
| `useMatter` | `boolean` | `false` | Not currently available. Homebridge has no Matter device type for ovens, dishwashers, washers or dryers, so every SmartHQ appliance falls back to HomeKit (HAP) regardless of this setting. Kept so existing configuration files stay valid, and hidden from this form until Homebridge gains those device types. |
| `matterOnly` | `boolean` | `false` | Not currently available, and unsafe to enable: because no SmartHQ appliance has a Matter device type in Homebridge, turning this on stops the accessory being published at all. Kept so existing configuration files stay valid, and hidden from this form. |
| `keurig` | `boolean` | - | Enable HomeKit services for the built-in Keurig K-Cup brewer on refrigerators that have one (e.g. PYE22PYNHFS). Leave unset to auto-detect from the appliance. Set false to disable even on supported models. Set true to force-enable if auto-detect misfires. |
| `hotWaterTemp` | `number` | - | Temperature the K-Cup Hot Water switch heats to. Leave unset for 190°F on Keurig models and 185°F on fridges with a plain hot water dispenser, which do not heat at 190°F. |
| `keurigOnly` | `boolean` | - | On a refrigerator with a built-in Keurig, skip the main Refrigerator HomeKit accessory and publish only the Keurig sub-accessory. Useful if you only care about the coffee maker and want to declutter Apple Home. |
| `firmware` | `string` | - | Firmware Override |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the SmartHQ service. |
| `logging` | `string` | `` | Overrides the plugin logging level for this device only. None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard. |
| `defaultOperationMode` | `string` | `cool` | The SmartHQ mode applied when the air conditioner service is switched on in HomeKit. Only applies to air conditioners. |
| `createSeparateFanService` | `boolean` | `false` | If enabled, a separate fan service is exposed for fan-speed control (0% = auto, 1-33% = low, 34-66% = medium, 67-100% = high). Only applies to air conditioners. |
| `showDryModeSwitch` | `boolean` | `true` | If disabled, the dry mode switch is not exposed in HomeKit. Only applies to air conditioners. |
| `showHeatMode` | `boolean` | `true` | If disabled, heat is removed from the HomeKit mode selector and the heat mode switch is not exposed. Turn this off for cooling-only models. Only applies to air conditioners. |
| `showModeSwitches` | `boolean` | `true` | If disabled, the individual mode switches (cool, heat, fan only, dry, energy saver) are hidden for a minimal tile. Note: heat and cool stay available in the HomeKit mode selector, but Apple's selector cannot hold the other modes — those would then only be reachable from the SmartHQ app. Only applies to air conditioners. |
| `showBakeSwitch` | `boolean` | `false` | Ovens only: expose a switch that starts a Bake at the target temperature. The oven thermostat already does this through its Heat mode, so this is only needed if you want a dedicated tile. |
| `showConvBakeMultiSwitch` | `boolean` | `false` | Ovens only: expose a switch that starts Convection Bake Multi at the target temperature. |
| `showConvRoastSwitch` | `boolean` | `false` | Ovens only: expose a switch that starts Convection Roast at the target temperature. |
| `showAirFrySwitch` | `boolean` | `false` | Ovens only: expose a switch that starts Air Fry at the target temperature. Only ovens with an Air Fry mode will respond. |
| `showSmartDrySwitch` | `boolean` | `false` | Dehumidifiers only: expose a switch for the Smart Dry fan mode. Turning it on sets Smart Dry; turning it off, or choosing a fan speed, goes back to a manual speed. |
| `ovenTemperatureSource` | `string` | `raw` | Ovens only: which temperature the oven tile shows. The cavity sensor is the oven's real temperature. The front panel number is what the oven itself shows, which can read 15-30°F higher while it heats. Upper (or single) oven only. |
| `cookModeCavity` | `string` | `upper` | Double ovens only: which cavity the mode switches above start. Many double ovens only offer Convection Bake, Convection Roast and Air Fry in the lower oven - if the switches do nothing on yours, pick Lower Oven. |
| `showRunningSwitch` | `boolean` | `false` | Washers, dryers, and combination washer/dryers only: expose a read-only switch that shows whether the machine is running. |
| `showEnergy` | `boolean` | `false` | Any appliance: add a tile showing ESTIMATED power (W) and total energy (kWh). SmartHQ reports no real power readings, so the plugin works them out from what the appliance does report - cycle phase, mode, setting and temperatures. On washers and dryers this tile replaces the Show Running Switch tile, so re-select it in any automations. Coffee makers, microwaves, Advantium ovens, beverage centres and water softeners show a fixed average until the plugin reads their state. |
| `energyProtocol` | `string` | `hap` | Matter only (recommended on iOS/iPadOS 27 or later): the tile is a Matter outlet (always On for always-on appliances like fridges and filters) with power and energy measurement. Apple Home shows the watts on the tile and in its Energy view. Needs Homebridge 2.2.1 or later with Matter enabled for this bridge, and the bridge's Matter QR code added to Apple Home. The appliance's other tiles stay as they are. If Matter is unavailable the plugin falls back to HAP and logs why. HAP: an outlet with Eve power characteristics. Apple Home shows only On/Off; the Eve, Controller for HomeKit and Home+ apps show the watts and kWh. |
| `showEnergyInHome` | `boolean` | `false` | HAP only. Apple Home cannot display HAP power readings, so this adds a light sensor linked to the running tile whose lux reading is the estimated watts (e.g. 1230 lx = 1230 W). Turn on "Show as Single Tile" for the accessory in the Home app to keep it with the running tile. Not needed with Matter. |
| `energyStandbyWatts` | `number` | - | Idle draw. For always-on appliances (fridge, beverage centre, filter, softener) the average over a day. Leave blank for the appliance default - see the README for each appliance's defaults. |
| `energyMotorWatts` | `number` | - | Drum motor (laundry), wash pump (dishwasher), fan (hood, AC, ice maker), turbo boost (fridge), or the lower cavity element (double oven). Leave blank for the default. |
| `energySpinWatts` | `number` | - | Washers and washer/dryers only: draw during high-speed spin. Default 400. |
| `energyHeaterWatts` | `number` | - | The main load at full output: water heater (washer 1800, dishwasher 1200), dryer element (2400; heat pump dryer about 700, gas 0), oven element (3500), induction burner (2200), AC or ice maker compressor (900 / 120), water heater (550 heat pump; 4500 for an element tank), Keurig tank (700). Use 0 for a hot-fed top-loading washer. |
| `showFilterBattery` | `boolean` | `false` | Water filters only: expose the filter life percentage as a battery. The Home app shows this on the accessory's settings screen rather than as a tile of its own, and warns you when it drops to 10%. |
