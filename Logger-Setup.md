# Logger Setup

HunterLog can send each logged QSO to your main logging program. Open
**CONFIGURATION** and select the **Logger** tab to choose a logger and enter
its connection details. Keep the logger running and configure it to accept
connections from HunterLog.

When a logger runs on the same computer, use `127.0.0.1` as its host. If it
runs on another computer, enter that computer's IP address. The selected
logger's own settings or documentation are the authority for its port number.
HunterLog's initial defaults are **TCP (Logger32)**, host `127.0.0.1`, port
`1234`, and **Use QSO staging** enabled. These are starting values, not
necessarily the defaults configured in your logger.

Most logger options send ADIF-formatted QSO data, but the transport and any
extra commands differ. HunterLog also keeps a local ADIF backup in `hunter.adi`.

## TCP (Logger32)

Sends the ADIF QSO record over a TCP connection. This is the general choice for
Logger32 and other logging software configured to receive ADIF over TCP.

**Settings:** Remote ADIF Host and Remote ADIF Port. The initial port value is
`1234`; use the port your logger is listening on.

**QSO staging:** Not supported. HunterLog will still log the QSO to the
selected TCP logger when you log it.

## UDP (Log4OM)

Sends a raw ADIF QSO record over UDP. This option is useful for Log4OM or
another logger configured to receive raw ADIF datagrams.

**Settings:** Remote ADIF Host and Remote ADIF Port. HunterLog lists `2234` as
a common Log4OM port; check your Log4OM configuration.

**QSO staging:** Not supported by this generic UDP option. To use HunterLog's
Log4OM-specific commands and award-reference data, choose the separate
**Log4OM** option below.

## AcLog (N3FJP Amateur Contact Log)

Uses AcLog's TCP interface and its command format rather than sending a plain
ADIF record. AcLog must be running and its TCP interface enabled.

**Settings:** Remote ADIF Host and Remote ADIF Port. HunterLog lists `1100` as
a common AcLog port; verify the port in AcLog.

**QSO staging:** Supported. When you select a spot, HunterLog can send the
callsign and available QSO details to AcLog's entry form. It can trigger
AcLog's callsign lookup and populate fields such as the reference, grid,
frequency, and mode. When you log the matching callsign in HunterLog, it asks
AcLog to enter the staged contact. If the staged callsign does not match, it
sends the QSO as a record instead.

## Log4OM

Uses Log4OM's UDP logging format, including its command wrapper. HunterLog
also adds Log4OM award-reference data for the QSO, including POTA references
when present.

**Settings:** Remote ADIF Host and Remote ADIF Port. HunterLog lists `2234` as
a common Log4OM port. Log4OM's remote-control interface also uses UDP port
`2241` for staging commands.

**QSO staging:** Partially supported. Selecting a spot sends its callsign to
Log4OM, and HunterLog clears the staged callsign after logging. The Log4OM
remote-control commands for filling other fields have been found unreliable;
do not expect full QSO-form prepopulation. The QSO itself is sent to Log4OM
when you log it.

## WSJT-X UDP

Sends WSJT-X-compatible UDP QSO-logged messages to a listener, along with an
ADIF message. This is intended for compatible logging applications, including
MacLoggerDX.

**Settings:** Remote ADIF Host and Remote ADIF Port. `2237` is a common WSJT-X
UDP port. Configure the receiving application to use the same host and port.

**QSO staging:** Not supported.

## Wavelog

Sends the QSO to your Wavelog instance using its API rather than a local
host-and-port connection. A Wavelog account and API key are required.

**Settings:**

- **Wavelog instance URL:** Enter the base address of your Wavelog site, for
  example `http://192.168.1.30:8086`. Do not append an API endpoint.
- **Wavelog API key:** Create or find an API key in Wavelog's **API Keys**
  settings.
- **Wavelog station profile:** Enter the URL and API key, then use the refresh
  button to load the available profiles and select the one HunterLog should
  use. Wavelog requires an explicit station profile for logged QSOs; it does
  not automatically use its currently active profile. Your HunterLog **My
  Gridsquare** setting must match the selected Wavelog station profile's grid.

**Advanced Wavelog Integrations:** This separate checkbox enables HunterLog to
send radio frequency and mode information to Wavelog's radio API, where the
radio appears as **HUNTERLOG**. Restart HunterLog after changing this setting.

**QSO staging:** Not supported. The advanced integration reports radio
frequency and mode; it does not stage a QSO.

## QRZ.com

Sends logged QSOs to your online QRZ.com logbook. This feature requires a QRZ
subscription that includes logbook API access.

**Settings:** Enter your QRZ logbook API key. No host or port is needed.

**QSO staging:** Not supported.

## About QSO staging

With **Use QSO staging** enabled, HunterLog attempts to prefill a supported
logger when you select a spot. This is separate from logging: the QSO is sent
to the logger when you submit it in HunterLog. The setting is enabled by
default, but staging currently has useful support in **AcLog** and limited
callsign staging in **Log4OM**. Other logger types ignore staging, so you can
leave it enabled or turn it off without changing how those loggers receive
completed QSOs.
