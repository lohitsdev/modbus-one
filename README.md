# Modbus One for Windows

Connect to Modbus RTU or TCP devices, check readings against the display and export a commissioning record to Excel. Windows x64 only.

[Download the Windows installer](https://github.com/lohitsdev/modbus-one/releases/latest/download/ModbusOne-Setup.exe) · [Portable ZIP](https://github.com/lohitsdev/modbus-one/releases/latest/download/ModbusOne-Portable.zip) · [Release history](https://github.com/lohitsdev/modbus-one/releases)

The current pilot has no Windows publisher certificate. Review the release details and your organization's software policy before installing. The app opens in the simulator and starts in read-only mode. Verify the model, firmware, wiring, units and register format before using a reading.

## Update a deployed copy

Users of 0.4.0 or earlier need to install an update-enabled build once. Save local projects before switching versions.

In 0.5.0, choose **Updates > Check for updates** to find 0.5.1. From 0.5.1 onward, a new software or register library release gets its own bottom-right notification. Select **View update** for details, **Remind later** to wait an hour, or **×** to dismiss that version. Try **Updates > Preview alerts** to see both examples without downloading anything.

Open **Updates** to see separate versions for the software and the register library. The app checks GitHub daily unless you turn off that option. It verifies the publisher signature on release metadata and the SHA-256 digest of each download. You choose what to install.

- **Software** opens the installer after confirmation or extracts a portable copy to a new folder. Stop hardware polling first.
- **Register library** replaces the local map collection without reinstalling the app. Reopen a device to use updated definitions. The previous library can be restored.

The built-in maps and monitoring work offline. Update checks fetch public release information without sending your projects, device configuration or readings.

## Requests

- [Request a device library or report incorrect registers](https://github.com/lohitsdev/modbus-one/issues/new?template=library.yml)
- [Request a feature](https://github.com/lohitsdev/modbus-one/issues/new?template=feature.yml)
- [Browse existing requests](https://github.com/lohitsdev/modbus-one/issues)

GitHub sign-in is required to submit. Issues are public. Include the manufacturer, exact model, firmware, desired signals and any public manual reference. Keep site information, credentials, project files and restricted documents private.

This repository distributes Windows builds, signed update information and register maps. Device coverage varies by model and revision. See the notices included with the application for source details.
