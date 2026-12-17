<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Strata Deck: modular PC controller" src="assets/banner-light.svg" width="100%">
</picture>

<br>

**A desk controller that grows with you.** One main unit with 8 keys, a rotary knob and a display, plus fader modules that snap on at the side. No cables between the modules.

<br>

![Status](https://img.shields.io/badge/status-pre--release%200.9.0-orange)
![Platform](https://img.shields.io/badge/app-Windows%2011-0078D4)
![MCU](https://img.shields.io/badge/MCU-RP2040%20%2B%20STM32G030-5eead4)
![License](https://img.shields.io/badge/license-private%20use-lightgrey)

[Downloads](../../releases) · [Features](#features) · [Modules](#modules) · [Build it](#build-it-step-by-step) · [Hardware status](#hardware-status-read-this-first) · [License](#license)

</div>

<br>

<p align="center">
  <img src="assets/hero.jpg" alt="Rendering of the Strata Deck main unit with three fader modules" width="100%">
</p>

> **Honest status:** the main unit and a chain of three fader modules are built and confirmed on real hardware. The newer modules (rotary, level, keys, display) and firmware 0.3 exist as designs and compiled code only. **They are untested on hardware.** Details in [Hardware status](#hardware-status-read-this-first).

## Why Strata Deck

* **Modular.** Start with the main unit, add modules when you want them. Modules join through a 4 pin magnetic pogo connector, so power and data pass from module to module without a cable.
* **Made for Windows.** A companion app with a black retro look (German and English) sets per app volume, screen brightness per monitor, sends key combos, types text and launches programs.
* **Profiles that follow you.** The app switches the device profile when a chosen program is in the foreground.
* **Printable and buildable.** Enclosure STL/STEP files, KiCad boards with JLCPCB production data, firmware source and a shopping list are included.

## Features

| Feature | Description |
|---|---|
| **8 keys** | Each key sends a key combo, types a text or starts a program. |
| **Rotary knob with push button** | Turn for volume or screen brightness, press for a second action. |
| **1.14 inch IPS display** | Shows the active profile and the volume levels. |
| **Fader modules** | 45 mm travel, one STM32G030 per module, optional RGB status LED. Flashable through the module chain. |
| **Windows app** | Per app volume, brightness per monitor (HDR monitors through the Windows SDR brightness slider, other monitors through DDC/CI), macros, profiles, German and English UI. |
| **Updates from the app** | A "device update" area flashes modules and the main unit with one click (new in firmware 0.3 and the app, untested on hardware). |

<p align="center">
  <img src="assets/app.png" alt="Screenshot of the Strata Deck Windows app" width="80%"><br>
  <sub>The Windows app. The screenshot carries a watermark and was taken without a connected device.</sub>
</p>

## Modules

All modules share the same base circuit (STM32G030F6P6, 3.3 V regulator, status LED, pogo connectors left and right) and the same 25 mm wide enclosure, except the display module which is twice as wide.

| Module | What it does | Status |
|---|---|---|
| **Fader** | 45 mm slider with a printed cap, RGB status LED optional | Built, 3 modules confirmed in a chain |
| **Rotary** | Two EC11 encoders with push buttons, stacked | Designed, not ordered, untested |
| **Level** | Vertical bar of 7 LEDs (5 green, 2 yellow) | Designed, not ordered, untested |
| **Keys** | 3 Kailh Choc v1 keys in hot swap sockets, on a plug-on board | Designed, not ordered, untested |
| **Display** | Same 1.14 inch display as the main unit, with a fader beside it, 50 mm wide | Designed, not ordered, untested |

<p align="center">
  <img src="assets/modules_concept.jpg" alt="Concept mockup of the device with rotary, keys, level and display modules" width="100%"><br>
  <sub>Rough concept mockup of the planned module family. Not built, positions and window sizes are assumptions.</sub>
</p>

## Module connection: dovetail

Since 16.12.2026 the enclosures join with a vertical dovetail instead of dowel pins and magnets. Modules slide in from above. There are no pins and no glue, the tongues and grooves are part of the wall. The 4 pin pogo connector carries power and data.

<p align="center">
  <img src="assets/dovetail_concept.jpg" alt="Dovetail joint between the modules, concept rendering" width="100%"><br>
  <sub>Concept rendering. The dovetail is in the CAD model but <b>not printed yet</b>. The clearance (0.20 mm per flank) will be set after the fit test print.</sub>
</p>

## How it is built

<p align="center">
  <img src="assets/exploded.jpg" alt="Exploded rendering of the main unit and the modules" width="100%"><br>
  <sub>Exploded view from the CAD model (build123d). The rendering still shows the earlier module joint.</sub>
</p>

* **Main unit:** Pico clone (V1081, RP2040), 8 key switches, EC11 encoder, ZJY_114_IPS_LCD_8P display (ST7789, 240 x 135). Enclosure 100 x 94 x 16 mm.
* **Modules:** STM32G030F6P6 per module, UART chain, 25 x 94 x 16 mm enclosure.
* **Boards:** KiCad, 1.6 mm, two layers, SMD parts assembled by JLCPCB.
* **Software:** C# with .NET 10 and Avalonia, NAudio for per app volume.

## Photos

<p align="center">
  <img src="assets/photo_top.jpg" alt="Printed Strata Deck with three fader modules, seen from above" width="49%">
  <img src="assets/photo_front.jpg" alt="Printed Strata Deck seen from the front with faders at the back" width="49%">
</p>

## Hardware status (read this first)

Status as of the project files, 16.12.2026.

**Confirmed on hardware**

* Main board with keys, display and rotary encoder
* Three fader modules flashed and chained, also with the boards installed in the enclosures
* Fader direction, device detection in the app, typing umlauts, brightness on an external monitor
* Printed enclosure parts of the main unit, modules and end cap, screws DIN 84 M2 x 8 and M2 x 12

**Not tested yet**

* Rotary, level, keys and display modules (boards not ordered)
* Firmware 0.3 of the main unit (BOOTSEL bridge for updates), module firmware 0.2 variants, and the "device update" area of the app
* The dovetail module joint (not printed)
* LED variant of the modules, English texts of the app, laptop screen brightness, long term runs, Windows 10

## Build it step by step

1. **Read the shopping list** and order the parts: [EINKAUFSLISTE.md](EINKAUFSLISTE.md) (German).
2. **Order the boards** at JLCPCB with the production data in [platinen/](platinen/).
3. **Print the enclosure**: [gehaeuse/DRUCKEN.md](gehaeuse/DRUCKEN.md).
4. **Solder** the hand mounted parts: [platinen/LOETEN.md](platinen/LOETEN.md). Measure unpowered before the first power up.
5. **Flash the firmware**: [firmware/FLASHEN.md](firmware/FLASHEN.md).
6. **Assemble**: [gehaeuse/ZUSAMMENBAU.md](gehaeuse/ZUSAMMENBAU.md).
7. **Install the app** and set it up: [pc-app/ANLEITUNG.md](pc-app/ANLEITUNG.md).

The build guides are written in German.

> **Safety:** Build and use at your own risk. Never solder or mount a pogo socket upside down, the magnets then repel and +5V ends up on GND. Keep magnets and small parts away from children.

## Downloads

Ready made files (firmware `.uf2` and `.hex`, Windows app `StrataDeck.exe`) are on the **[Releases page](../../releases)**. Checksums: `firmware/SHA256SUMS.txt` and `pc-app/SHA256.txt`.

## License

* Own parts (enclosure, boards, shopping list, guides, own code, built firmware and app): Cults3D license "Cults - Private Use", plus the author's terms: private use only, no redistribution or upload (not even free of charge), no selling (also not of printed parts or finished devices). Changing and rebuilding for your own use is allowed. For commercial use, ask the author.
* Third party parts keep their own licenses, see the THIRD PARTY files in `firmware/`, `pc-app/` and `platinen/`.
* This is source available, **not** open source.

Full text: [LICENSE](LICENSE). Pictures marked "© 2026 Strata Deck" are watermarked.

---

## Zusammenfassung auf Deutsch

**Strata Deck** ist ein modularer PC-Controller: eine Haupteinheit mit 8 Tasten, Drehregler und 1,14-Zoll-Display, dazu steckbare Fader-Module mit 4-Pin-Magnet-Pogo-Verbindung ohne Kabel. Die Windows-App (Deutsch und Englisch) regelt Lautstärken je App, die Helligkeit je Bildschirm, sendet Tastenkombinationen, tippt Texte und startet Programme.

**Stand ehrlich:** Haupteinheit und drei Fader-Module sind gebaut und am Gerät bestätigt. Die neuen Module (Drehregler, Pegel, Tasten, Display), die Firmware 0.3, das Geräte-Update in der App und der Schwalbenschwanz als Modulverbindung sind **auf Hardware ungetestet** (Platinen nicht bestellt, Schwalbenschwanz nicht gedruckt).

**Nachbau:** Einkaufsliste lesen, Platinen bei JLCPCB bestellen, Gehäuse drucken, löten, Firmware flashen, zusammenbauen, App einrichten. Anleitungen liegen auf Deutsch in den Ordnern `platinen/`, `gehaeuse/`, `firmware/` und `pc-app/`. Fertige Dateien: [Releases](../../releases).

**Lizenz:** nur private Nutzung, keine Weitergabe, kein Verkauf. Fremdteile behalten ihre Lizenzen.
