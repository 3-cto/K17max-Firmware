# Keychron K17 Max custom firmware

This is a new custom firmware for the **Keychron K17 Max ISO RGB with encoder**. It adds a shorter sleep timer, a sleep shortcut, a numeric battery display, and seven lighting presets.

**Use this build only on the K17 Max ISO RGB with encoder.** The ISO variant includes Spanish ISO. The `.bin` is for the keyboard itself.

[Download v7 firmware (.bin)](https://raw.githubusercontent.com/3-cto/K17max-Firmware/main/k17_max_iso_custom_battery_save_firmware.bin)

## What changed

| Feature | How it works |
| --- | --- |
| **Sleep now** | On battery in wireless mode, hold **Ctrl**, tap the physical **RGB** key, then release both. Press any key to wake. |
| **Automatic sleep** | The default wireless idle timer is **5 minutes**. You can still adjust it in Launcher. |
| **RGB shutdown during sleep** | The keyboard blanks the keys and shuts down the RGB controller when it enters wireless sleep. |
| **Inverted Num Lock light** | While the keyboard is awake, the LED is lit when Num Lock is off and dark when it is on. |
| **Battery readout** | Press **Fn+B** on wireless battery power to show the estimated charge for **3 seconds**. Your previous lighting then returns. |
| **Seven lighting presets** | **Fn+Q** cycles forward and **Fn+A** cycles backward. The cycle starts with **Off**, then factory-style blue/yellow/red, white/magenta/deep blue, and golden amber/deep violet, each at **70%** and **25%** brightness. |
| **Wireless Launcher** | Keychron Launcher can configure the keyboard over the paired **2.4 GHz** receiver while the keyboard is awake. |

### Reading the battery display

The F-key shows tens and the top number row shows units. **F6 + 8** means **68%**, **F7** alone means **70%**, and **F10 + 0** means **100%**.

| Estimated charge | Colour |
| --- | --- |
| 0–20% | Red |
| 21–50% | Yellow |
| 51–99% | Blue |
| 100% | Green |

![Firmware demo showing the Fn+B battery readout](https://i.imgur.com/erSdrgs.gif)

## Flash with QMK Toolbox

Flashing can reset custom keymaps. If you want to keep yours, export the layout from Launcher first.

1. Open **QMK Toolbox**, turn **Auto-Flash** off, and select `k17_max_iso_custom_battery_save_firmware.bin`. [QMK Toolbox downloads](https://github.com/qmk/qmk_toolbox/releases)
2. Set the keyboard to **Cable** mode and unplug its USB cable.
3. Hold **Esc** while plugging the cable back in. Release it when Toolbox shows **STM32 DFU** (`0483:DF11`). On Windows, if Toolbox reports `NO DRIVER`, use **Tools → Install Drivers** before continuing. [Keychron’s Windows flashing guide](https://www.keychron.com/blogs/news/qmk-firmware-update-tutorial-windows)
4. Click **Flash** once. Leave the cable connected until the log shows `Download done.` and the keyboard restarts.
5. To try the wireless features, unplug the cable, switch to **2.4 GHz**, and press a key to reconnect.

![Successful firmware flash in QMK Toolbox](https://i.imgur.com/V722jjD.png)

## Checksum and recovery

SHA-256 for `k17_max_iso_custom_battery_save_firmware.bin`

```text
c53db179d9db339fd3d493dbf8e4b9afa1ca0a0b48767d3334b2b4c98109f5e1
```

To roll back, download **K17 Max ISO RGB Version Firmware** from Keychron and flash that `.bin` using the same Cable mode and Esc procedure. [Official Keychron firmware downloads](https://www.keychron.com/pages/firmware-and-json-files-of-the-keychron-qmk-k-pro-and-k-max-series-keyboards)

## Source

This build uses Keychron’s QMK fork, based on `2025q3` commit `c5d998442710b38650903937249144a0cd728ebe`. The corresponding v7 source is pending publication. [Keychron QMK source](https://github.com/Keychron/qmk_firmware) · [QMK licensing](https://docs.qmk.fm/license_violations)
