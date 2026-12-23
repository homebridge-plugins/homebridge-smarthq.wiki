Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check the credentials match the SmartHQ mobile app, and that your appliances are connected in that app
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart
- If the SmartHQ login page opens for the wrong region (for example a US account behind European DNS), set **Account Region** in the plugin settings, then restart

## Two-Factor Authentication (2FA)

If your SmartHQ account has 2FA turned on, the log shows `Your SmartHQ account has two-factor authentication (2FA) turned on...`

- Check your email for the verification code. The plugin only supports codes sent by email
- Enter it in the plugin's **2FA Verification Code** setting, then restart Homebridge
- After one successful login the plugin saves a token, and the code box can be left empty

If the log shows `2FA verification failed: ... was not accepted (wrong or expired)`:

- A new code has been emailed to you
- Enter it in **2FA Verification Code**, then restart Homebridge

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- Check the device works in its own manufacturer app first - the plugin can only see what the account sees

## "Device Type Not Supported"

If the log shows `Device Type Not Supported: "..." (model ...)`, the plugin does not know this kind of appliance yet.

- Please [open a support request](https://github.com/homebridge-plugins/homebridge-smarthq/issues/new/choose) and include that log line, so support can be added

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-smarthq/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-smarthq/issues/new/choose) and include your Homebridge log
