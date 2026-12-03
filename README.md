# HP DeskJet F4180 Driver for macOS Tahoe 26.6.1

A community-built driver for HP DeskJet F4100 series printers on modern macOS systems.

This project brings the HP DeskJet F4180 back to life on modern Macs using Apple Silicon and macOS Tahoe.

## Download

**[Download the latest HP DeskJet F4100 Driver (.pkg)](https://github.com/Nikitatsivinsky/HP-Deskjet-F4180-Driver-.pkg-on-Tahoe-26.6.1/raw/refs/heads/main/HP-DeskJet-F4100-Driver-1.0.0.pkg)**

Download the installer from the Releases section.

## Tested configuration

| Component | Configuration |
|---|---|
| Printer | HP DeskJet F4180 |
| Connection | USB |
| macOS | Tahoe 26.6.1 |
| Mac architecture | Apple Silicon |
| Driver | HPLIP 3.23.12 (hpcups) |

The included PPD supports the HP DeskJet F4100 series. HP DeskJet F4180 has been tested successfully.

## Installation

1. Connect your HP DeskJet F4180 to your Mac using USB.
2. Turn on the printer.
3. Download `HP-DeskJet-F4100-Driver-1.0.0.pkg` from Releases.
4. Open the downloaded `.pkg` file.
5. Follow the macOS Installer instructions.
6. Enter your administrator password when requested.

The installer copies the driver, the required JPEG library and the printer's PPD profile. It also attempts to detect the connected USB printer and create a print queue automatically.



## Important: Manual printer setup

If macOS does not automatically create the printer queue, add the printer manually.

1. Open **System Settings → Printers & Scanners**.
2. Click **Add Printer, Scanner or Fax**.
3. Select **HP Deskjet F4100 series** in the Default tab.
4. Check that the connection type is **USB**.
5. In the **Name** field, you can leave the suggested name or enter your own.
6. The **Location** field can be left unchanged.
7. In the **Use** dropdown, select exactly:

   **HP Deskjet f4100 Series, hpcups 3.23.12**

8. Click **Add**.

**IMPORTANT:** Do not leave the printer set to AirPrint or Generic Printer. You must select **HP Deskjet f4100 Series, hpcups 3.23.12**.

This selection is essential for the custom driver to work.

## How it works

The project uses the HPLIP 3.23.12 `hpcups` print filter, adapted to compile on macOS.

Included components:

- `hpcups` — HP printer filter.
- `libjpeg.8.dylib` — required JPEG library.
- `hp-deskjet_f4100_series.ppd` — printer description file.
- `postinstall` — installation script for configuring the driver and print queue.

## Troubleshooting

**The printer is detected but does not print**

Open Printers & Scanners, remove the incorrectly configured queue if necessary, add the printer again and select:

**HP Deskjet f4100 Series, hpcups 3.23.12**

**The printer is not detected**

- Make sure the printer is powered on.
- Check the USB cable and connection.
- Reconnect the printer.
- Restart the printer and try again.

**macOS displays a security warning**

The installer is currently unsigned with an Apple Developer ID certificate. Review the security warning and only proceed if you trust the source.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or supported by HP Inc.

Use at your own risk.

HPLIP and libjpeg-turbo are third-party components. Their respective licenses and copyright notices apply.

## Credits

- [HPLIP](https://developers.hp.com/hp-linux-imaging-and-printing)
- [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo)

Created and tested by [@Nikitatsivinsky](https://github.com/Nikitatsivinsky).

If this project helped you bring your old HP printer back to life, give it a ⭐!
