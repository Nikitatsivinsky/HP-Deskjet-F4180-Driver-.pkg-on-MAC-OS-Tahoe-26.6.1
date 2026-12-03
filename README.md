# HP DeskJet F4180 Driver for macOS Tahoe

A community-built HP DeskJet F4100 series printer driver for modern macOS systems, including macOS Tahoe 26.6.1.

This project aims to bring an old but still working HP DeskJet F4180 printer back to life on modern Macs using Apple Silicon.

## Download

**Latest installer:** [Download HP DeskJet F4100 Driver (.pkg)](../../releases/latest)

Download the `.pkg` installer from the Releases section of this repository.

## Tested configuration

| Component | Tested configuration |
|---|---|
| Printer | HP DeskJet F4180 |
| Printer connection | USB |
| macOS | Tahoe 26.6.1 |
| Mac architecture | Apple Silicon |
| Driver | HPLIP 3.23.12 (`hpcups`) |

The included PPD supports the HP DeskJet F4100 series. Other models in this series have not yet been independently tested.

## Installation

1. Connect your HP DeskJet F4180 to your Mac using USB and turn it on.
2. Download the installer from [Releases](../../releases).
3. Open `HP-DeskJet-F4100-Driver-1.0.0.pkg`.
4. Follow the macOS Installer instructions.
5. Enter your administrator password when requested.
6. Once installation is complete, open **System Settings → Printers & Scanners** and check that the printer is listed.

The installer copies the driver, its required JPEG library and the printer's PPD profile. It also attempts to detect the connected USB printer and create a print queue automatically.

## macOS security notice

This package is currently unsigned with an Apple Developer ID certificate. macOS may display a security warning when opening it.

Only install software if you trust its source. If macOS blocks the installer, you may need to use Finder's **Control-click → Open** option and review the security prompt.

## How it works

The project uses the HPLIP 3.23.12 `hpcups` print filter, adapted to compile on macOS.

The installer includes:

- `hpcups` — the HP printer filter.
- `libjpeg.8.dylib` — the required JPEG library.
- `hp-deskjet_f4100_series.ppd` — the printer description file.
- An installation script that configures the CUPS print queue.

## Troubleshooting

**The printer is not detected**

- Check that the printer is powered on.
- Check the USB connection.
- Reconnect the printer and restart it.
- Open System Settings → Printers & Scanners and check the printer list.

**The printer is installed but does not print**

- Check that the correct printer queue is selected.
- Make sure the printer is not paused.
- Try restarting the printer and sending a new test page.

**The installer reports a security warning**

The package is not signed with an Apple Developer ID certificate. Review the macOS security prompt before allowing installation.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or supported by HP Inc. Use it at your own risk.

HPLIP and libjpeg-turbo are third-party components. Their original licenses and notices apply; see the corresponding upstream projects and license files.

## Credits

- [HP Linux Imaging and Printing (HPLIP)](https://developers.hp.com/hp-linux-imaging-and-printing)
- [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo)

Created and tested by [@Nikitatsivinsky](https://github.com/Nikitatsivinsky).

If this driver helped you bring your old HP printer back to life, consider giving the project a ⭐!
