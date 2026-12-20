# QMX Backup / Restore & Firmware Update

[![Launch the tool](https://img.shields.io/badge/%E2%96%B6%20LAUNCH%20THE%20TOOL-open%20in%20Chrome%20or%20Edge-2ea44f?style=for-the-badge)](https://sparks72.github.io/QMX-Backup-Restore-Firmware-Update/)

### ▶ [Open it now](https://sparks72.github.io/QMX-Backup-Restore-Firmware-Update/)

A browser tool for the QRP Labs **QMX / QMX+**. It backs up every setting and restores it intelligently, and it can carry out the whole firmware update. There's nothing to install or download: click the link above in **Chrome or Edge** (Windows, Mac, Linux or ChromeOS), plug in your QMX, and click **Connect**.

## What it does

- **Backup:** reads all settings over CAT and saves them as a JSON file.
- **Smart Restore:** compares the backup with the radio and writes only the settings that differ. It skips settings the current firmware no longer has, matches band settings by band name (so backups move between QMX and QMX+), and never writes *Band version*.
- **Firmware update, no PuTTY needed:**
  - goes into update mode through the QMX terminal menu (System → Update firmware), finding items by name rather than by counting key presses, because the menus remember their position and change between versions
  - never presses Enter on anything containing "factory" or "reset", and stops on anything unexpected
  - backs up first, then writes the firmware file straight onto the QMX drive
  - **streamlined mode:** choose the firmware file, then click the big **START UPDATE** button and the tool does the rest; choosing the file alone never starts anything, and downgrades and re-installs get a warning
- **Save terminal capture:** records exactly what the radio sent, for bug reports.
- **Safe when the QMX crashes or hangs:** if the QMX stops answering or drops off USB during a read or restore, the tool stops within seconds instead of waiting for ever, names the setting it was reading or writing, and leaves that setting out next time so the rest can still be restored. It reconnects by itself when the QMX is back.
- **Leaves out settings with known firmware bugs**, at present *Extended WSPR* (its new No / Yes / Type-2 only list can crash the QMX until QRP Labs' fix). Untick **Leave out settings that can crash the QMX** to include them again.

## How to use

1. Connect the QMX by USB and open **[the tool](https://sparks72.github.io/QMX-Backup-Restore-Firmware-Update/)** in Chrome or Edge.
2. Close PuTTY or any other program that's using the QMX's COM port.
3. Click **Connect** and pick the QMX's port.
4. To update the firmware: **Update Firmware…**, then follow the steps in the window. If the QMX drive doesn't appear on the PC, switch the QMX off and on.

## Notes

- It needs the Web Serial API, so it works in Chrome and Edge but not in Firefox or Safari.
- Tested on a QMX+ with firmware 1_04_010 to 1_04_015.
- It's a single HTML file, so you can also download `index.html` and open it locally. Device names in the port picker show more clearly on the GitHub Pages version.

73, Paul DJ0CU / G4ADF

---

## ☕ Support

If this tool has been useful to you, you're welcome to buy me a coffee: **[paypal.me/PaulHarrison810](https://paypal.me/PaulHarrison810)**

More of my free browser tools: **[sparks72.github.io](https://sparks72.github.io/)**
