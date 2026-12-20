# Hunterlog User Guide

## Starting Hunterlog

Launch the Hunterlog executable or application for your platform. Set your callsign and six-character Maidenhead gridsquare under **Configuration > General** before hunting. The default data and configuration are stored locally for the application.

The footer shows the Hunterlog application version and SQLite database schema version.

## Main screen

The main menu is at the top and includes:

- **Configuration**: application, radio, logger, program, scanning, WSJT-X, and QRZ.com settings
- **Stats**: POTA, SOTA, WWFF, and imported logging statistics
- **Map**: map views and hunting information
- **Extras**: maintenance, migration, debug, and file tools
- Refresh control
- Configured alerts

Below the menu are the QSO entry fields and activator/reference information panels. The filter bar sits above the spot table.

## Spot viewer

The spot table shows the activator, spot time, frequency, mode, location, reference, latest comment, hunt status, and source program.

- Click a row to load its QSO, activator, and reference information.
- Click a frequency button to QSY the configured CAT interface.
- Click the comment text or comment count to open spot comments.
- The hunted checkbox shows and updates the current hunted state.
- The hide action can remove a spot from normal views.
- Column visibility, density, sorting, pagination, and quick-search settings can be changed from the table toolbar.
- Activator and reference badges show available operator, location, and reference hunt totals.

The table reloads when filters or spot data change.

## Filters

Use the filter bar to limit the spot table by:

- Hide QRT
- Hide hunted
- Only new references
- Show hidden spots
- Band
- Mode
- Continent
- Region
- POTA location
- Special Interest Group/program

The **Clear** button resets the filters. Filter selections are stored in browser-local storage and persist between runs.

Use the table quick-search box to search the loaded spot data. The toolbar can also change table density and show or hide columns.

## QSO entry

Clicking a spot fills the QSO fields from its activation data:

- Callsign
- Frequency
- Mode
- Sent RST
- Received RST
- Reference and program
- Date and time
- Comments
- Grid and location information

Frequency values are entered in kilohertz. Callsign and reference fields can also be entered manually. Leaving a reference field triggers reference lookup and fills available information.

The QSO timer can be stopped or replaced with a manual time. Press **Escape** or use **Clear** to clear the current QSO entry.

### Logging buttons

- **Log**: saves the QSO locally and sends it to the configured master logger
- **Spot + Log**: logs the QSO and posts or re-posts the POTA spot
- **Spot**: posts or re-spots the POTA activation without logging a QSO
- **Clear**: clears the QSO entry and reference information
- **Multiop**: allows logging the activation for additional operators
- **N-FER**: allows entering additional POTA references activated together

Only POTA spotting is currently supported. Spot + Log and Spot use POTA activation, frequency, mode, RST, QTH, and comment fields.

### POTA spot comments

The POTA comment can include:

```text
[RST QTH] optional comments
```

For example, `RST Sent=57` and `QTH String=South TX` produces:

```text
[57 South TX]
```

Text in **Comments** is appended after the bracketed RST/QTH portion.

### Multi-operator logging

Use **Multiop** to enter comma-separated additional callsigns. Hunterlog creates the additional QSO entries and sends them to the configured logger. Additional operators found in POTA spot comments may be filled automatically when the comment contains a `{With: CALL1,CALL2}` marker.

### Multi-reference (N-FER) logging

Use **N-FER** for POTA activations covering multiple parks. Enter the other park references, separated by commas.

The hunt count is updated for each reference. The ADIF log entry contains the combined POTA references and comments. POTA spot comments can also contain a Hunterlog/POTAPlus-style N-FER marker so other Hunterlog users can fill the additional references automatically.

## Activator information

Selecting a spot displays activator data, local hunt counts, POTA data when available, and parsed spot comments. Available actions include:

- Copy a spot as Markdown
- Copy a spot as plain text
- Open the activator's QRZ.com page
- Open RBN or PSK views for CW and digital callsigns

QRZ.com lookup credentials are configured under **Configuration > QRZ.com**. POTA activator data is used when associated with a POTA account.

## Reference information

Selecting a spot also displays the reference, title, program-specific data, location, and a map. The map, distance, and bearing use the reference and your configured gridsquare.

Supported reference types include POTA parks, SOTA summits, WWFF references, WWBOTA references, and WHOTA references.

## Configuration

Open **Configuration** from the top menu.

### General

- **My Callsign**: callsign used for logging
- **My Gridsquare**: six-character Maidenhead locator used for logging and distance calculations
- **Default TX Power**: default transmit power recorded in QSOs
- **Max spot age**: remove spots older than this number of minutes
- **QTH String**: text appended to POTA spot comments
- **Include RST in Spot**: include the sent RST in POTA spot comments
- **Match hunted on base callsign**: ignore portable suffixes and country prefixes when matching hunted callsigns

### Display

- Choose from the available light and dark themes
- Show spot age or full spot timestamps
- Highlight references never worked by the local database
- Swap RST sent/received field order
- Display distances in miles or kilometers
- Show or hide band-condition information
- Set a custom HamQSL band-condition image URL

Display settings are stored locally and can take effect without changing the database.

### CAT

Choose FLRIG, rigctld, ACLog, DXLabs, WSJT-X/MacLoggerDX, or Flex SmartSDR.

Set the host and port for the selected interface. Use `127.0.0.1` for a service running on the same computer.

Common defaults:

| Interface | Host | Port |
| --- | --- | --- |
| FLRIG | 127.0.0.1 | 12345 |
| rigctld | 127.0.0.1 | 4532 |
| ACLog | 127.0.0.1 | 1100 |
| DXLabs | 127.0.0.1 | 52002 |

Configure the CW and FT-x mode strings expected by the radio. Optional CW RIT offsets add a random or fixed frequency offset for CW QSY operations.

### Logging

Select one of:

- TCP
- UDP
- ACLog
- Log4OM
- WSJT-X UDP
- Wavelog
- QRZ.com

TCP/UDP/AClog/Log4OM/WSJT-X use a host and port. Common port examples are Log4OM 2234, ACLog 1100, and WSJT-X 2237.

**QSO staging** is available for compatible loggers and can be disabled.

For Wavelog, enter the instance URL and API key, refresh the station profile list, and select a station. The configured gridsquare should match the selected Wavelog station profile. Advanced Wavelog radio integration can provide radio frequency and mode to Wavelog.

For QRZ.com logging, enter the QRZ.com logbook API key. The separate QRZ.com tab stores the QRZ.com username and password securely in the operating-system keyring for lookups.

### Programs

Enable or disable POTA, SOTA, WWFF, WWBOTA, and WHOTA spot sources. Restart Hunterlog after changing enabled programs.

### Scanning

Set the scan dwell time in seconds and optional comma-separated modes to skip.

The spot toolbar provides:

- Previous spot
- Start/stop scan
- Next spot

Scanning uses the filtered and sorted spot list. It requires at least two qualifying rows. It stops automatically if only one or zero rows remain or if PTT is detected. PTT detection checks every 250 ms; if PTT detection is unavailable for the selected CAT interface, scanning must be stopped manually.

Keyboard shortcuts:

- `Ctrl+Left`: previous spot
- `Ctrl+Right`: next spot
- `Ctrl+Space`: start or stop scanning

### WSJT-X

Advanced WSJT-X integration monitors UDP packets and can:

- Mark recognized Hunterlog spots as hunted
- Highlight callsigns in WSJT-X
- Apply separate hunted, spotted, and new-reference highlighting colors
- Forward received QSOs to the configured master logger
- Save or forward received data according to forwarding settings

Set the WSJT-X server IP and UDP port only if they differ from the default values. Multicast addresses can be used when WSJT-X sends packets by multicast.

## Statistics

The **Stats** menu provides POTA import and helper tools:

- **Park Stats**: import `hunter_parks.csv` from POTA. This downloads and caches park metadata and hunted counts.
- **Operator Stats**: import a master ADIF log to calculate activator QSO counts.
- **Location Stats**: download POTA location metadata and calculate hunted park totals per location.
- **HamAlert**: generate unhunted POTA parks for a selected location

Hunterlog statistics are local convenience data, not an authoritative record. POTA.app is the authoritative source.

Park, location, and operator imports can take time. Re-importing park statistics replaces hunt counts from the newly imported CSV.

## Alerts

Configured alerts appear in the main menu area and can notify hunters of references or callsigns matching alert criteria. Dismissed alerts may return on the next spot refresh; snoozed alerts remain hidden for the configured snooze period.

Alert controls include:

- Previous and next alert
- Close/dismiss
- Snooze
- Close all alerts by holding Shift while activating Close

## Data and files

The application stores important local data in:

- `spots.db`: SQLite database containing configuration, QSO, park, location, alert, and hunting data
- `hunter.adi`: local ADIF backup of logged QSOs
- `index.log`: application log

Back up `spots.db` before upgrading or replacing an installation. The footer displays the database schema version, which can help with troubleshooting.