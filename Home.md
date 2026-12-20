# Hunterlog

Hunterlog is a cross-platform desktop spotting and hunting companion for POTA, SOTA, WWFF, WWBOTA, and WHOTA. It combines live spots, local hunt tracking, CAT control, and QSO logging in one application.

Hunterlog does not replace a master log. It sends QSOs to the logger or online logbook you configure and keeps a local copy in `spots.db` and `hunter.adi`.

This project was inspired by the [POTAPlus Chrome extension](https://dwestbrook.net/projects/potaplus/).

## Features

- Displays and filters live spots from POTA, SOTA, WWFF, WWBOTA, and WHOTA
- Tracks hunted references, activator QSOs, and POTA location totals
- Sends QSO data to TCP, UDP, ACLog, Log4OM, WSJT-X, Wavelog, or QRZ.com
- Supports CAT control through FLRIG, rigctld, ACLog, DXLabs, WSJT-X/MacLoggerDX, and Flex SmartSDR
- Provides POTA spotting and re-spotting
- Supports multi-operator and multi-reference (N-FER) logging
- Includes a filterable, sortable, configurable spot table and automatic spot scanning
- Integrates with WSJT-X for callsign highlighting, QSO detection, and optional logger forwarding
- Provides POTA, SOTA, WWFF, and WWBOTA maps and reference information
- Stores display preferences locally and application data in an SQLite database

## Supported platforms

Official build workflows produce Windows, macOS, and Linux packages. macOS builds may be unsigned; on macOS, a download can require removing the quarantine flag:

```bash
xattr -r -d com.apple.quarantine Hunterlog.app
```

## Installation

1. Download the latest release for your operating system from the [GitHub releases page](https://github.com/cwhelchel/hunterlog/releases).
2. Extract or install the package.
3. Launch Hunterlog.
4. Open **Configuration** and set at least your callsign and six-character Maidenhead gridsquare.

The application creates its local database and supporting files on first run. You can back up `spots.db` before upgrading but it's no longer necessary as Hunterlog will back it up before any database upgrades.

## First configuration

Open **Configuration** from the top menu. The dialog has these tabs:

- **General**: callsign, gridsquare, transmit power, maximum spot age, POTA QTH string, and base-callsign hunting matches
- **Display**: theme, spot age format, new-reference highlighting, RST field order, imperial units, band conditions, and HamQSL image URL
- **CAT**: radio control interface, host and port, CW/FTx mode names, and optional CW RIT offsets
- **Logging**: master logger or online logbook selection and connection settings
- **Programs**: enable or disable individual OTA spot sources
- **Scanning**: scan dwell time and comma-separated modes to skip
- **WSJT-X**: advanced integration, highlighting colors, UDP settings, and remote logger forwarding
- **QRZ.com**: lookup information for activators without a pota.app account

Saving configuration restarts or reloads the application interface as needed. Changing some options, like enabling/disabling OTA Programs, requires restarting Hunterlog.

## Supported spot programs

The Programs configuration can enable or disable:

- POTA
- SOTA
- WWFF
- WWBOTA
- WHOTA

Only enabled program sources are downloaded and processed.

## Master logging

Hunterlog can send QSOs to:

- Any logger that accepts adif via a TCP or UDP socket
- N3FJP's ACLog
- Log4OM
- Wavelog
- QRZ.com

Wavelog requires an instance URL, API key, and station profile. QRZ.com logging requires a QRZ.com logbook API key and the appropriate subscription. The WSJT-X tab can forward QSOs received from WSJT-X to the configured master logger.

## CAT control

Supported CAT interfaces are FLRIG, rigctld, ACLog, DXLabs, MacLoggerDX, and Flex SmartSDR.

Use `127.0.0.1` for the IP address when the CAT program runs on the same computer. Common ports are:

| Interface | Default port |
| --- | --- |
| FLRIG | 12345 |
| rigctld | 4532 |
| ACLog | 1100 |
| DXLabs | 52002 |

Flex SmartSDR requires a TCP CAT port configured in SmartSDR CAT.

## Resources

- [User Guide](User-Guide)
- [Hunterlog repository](https://github.com/cwhelchel/hunterlog)
- [GitHub issues](https://github.com/cwhelchel/hunterlog/issues)


