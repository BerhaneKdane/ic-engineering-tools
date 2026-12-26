# Plant dashboard

Reads a control system's values over OPC UA, judges each one, works out alarms from the I/O list limits,
keeps a 7-day history and shows everything on a web page on the engineer's own computer. Useful during
commissioning, loop checks and FAT/SAT, to see at a glance which signals are wrong.

![Values, alarms and differences](../images/plant-dashboard.png)

![24-hour trends with quality gaps](../images/plant-dashboard-trend.png)

| Rules | What they do |
| --- | --- |
| R1-R3, reading | Only the I/O list tags are read, and a tag with no node on the server is reported "not found"; values are only read, in one request per refresh, and there is no write code at all; a lost connection marks every value "disconnected", and the reader reconnects by itself |
| Q1-Q4, judging | Bad or uncertain status is shown as such, never as a normal value; no new value for too long is "stale"; outside the I/O list range is "out of range"; a unit or range on the server that differs from the I/O list is listed for review |
| A1-A5, alarms | An alarm comes in after a delay and goes out only past a deadband (no chattering); priority from the limit; acknowledge is local to the dashboard; while a value is not usable, its alarms are shown as suppressed, neither cleared nor raised |

**Security (IEC 62443 approach).** Read-only by design. The web page is served on 127.0.0.1 only. A server
that is not on the same computer is refused unless the connection is signed and encrypted with a trusted
certificate; passwords are taken from environment variables, never from files.

| Rules | What they do |
| --- | --- |
| S1-S4, security | Basic256Sha256 Sign & Encrypt, with certificates trusted both ways; login with a read-only account, so a write is refused by the server itself; a refused connection says why in plain words (login refused, certificate not trusted, wrong server certificate, no endpoint for that security); node names from a pattern, so Siemens-style names such as `ns=3;s="DB_AI"."1100_PT_001".PV` fit through settings |

All of this was tested against the simulator running in secured mode, including the refusals: wrong
password, anonymous login, untrusted certificate, wrong server certificate and an attempted write.

**Tags, ranges, units and alarm limits come from the project's I/O list**, so the dashboard fits a new plant
through its settings. It was tested end to end on an invented water treatment plant served by its own OPC UA
simulator, with scripted events: bad quality, frozen values, out-of-range values, alarms and a 15-second
outage.

Information only: the dashboard is not an operator screen and not the alarm system of record.
