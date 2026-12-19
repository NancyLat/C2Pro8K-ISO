# Keychron C2 Pro 8K (ISO) – VIA definition

An **unofficial** VIA definition file that lets the Keychron C2 Pro 8K ISO RGB work with [usevia.app](https://usevia.app) by loading it manually.

**Download:** [keychron_c2_pro_8k_iso_via.json](keychron_c2_pro_8k_iso_via.json)

## How to load it

1. Connect the keyboard with the cable, close Keychron Launcher if it is open, and open [usevia.app](https://usevia.app) in Chrome or Edge.
2. In *Settings*, enable **Show Design tab**.
3. In the *Design* tab, upload the JSON file. Keep the option for V2 definitions disabled.
4. Go back to the *Configure* tab and authorize the keyboard.

Before changing anything, save your current layout from *Save + Load* as a backup. Loading the file does not flash or modify the firmware.

## Notes

- Layers 0 and 1 are for Mac mode, layers 2 and 3 for Windows mode. Use the layer that matches the position of the switch on the keyboard.
- Key names in VIA use US labels, so on non-US layouts they may differ from what is printed on your keycaps.
- RGB effects can be selected in VIA, but the colors of *Per Key RGB* and *Mix RGB* have to be configured with Keychron Launcher.
- If the definition is lost (e.g. you cleared your browser data), just load the file again.

## What has been checked

- All 105 keys match the hardware layout in Keychron's QMK source (`2025q3` branch): matrix position, size and shape.
- The file passes the `@the-via/reader` validator.
- Tested on a real keyboard (firmware version: *[add yours]*): RGB brightness and key remapping work. Other features have not been tested.

## How it was made

I am not a developer. With the help of Claude (an AI assistant), I adapted Keychron's official ANSI definition to the ISO layout, based on the ISO hardware layout in Keychron's QMK source. All credit for the original firmware and definition goes to Keychron.

## Why it is not on usevia.app by default

VIA only accepts keyboards that are already in upstream QMK, and the C2 Pro 8K depends on AT32F405 support, which is still a [pending request](https://github.com/qmk/qmk_firmware/pull/25215) there. Keychron also provides its own [Launcher](https://launcher.keychron.com), which recognizes this keyboard.

## Disclaimer

Provided as is, without warranty. Use at your own risk.
