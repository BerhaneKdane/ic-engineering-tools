# I&C engineering tools

Four tools that take the repetitive, error-prone work out of instrumentation & control (I&C) engineering:
checking I/O lists, writing FAT/SAT test procedures from cause & effect matrices, reading instrument tags
from P&ID drawings, and watching a plant's values and alarms over OPC UA.

**One engine, any system.** Nothing about a client or a control system is written in the code. Column
names, tag formats, units, card types, matrix layouts, naming of feedbacks, alarm priorities: all of it
lives in a settings file per project. A new client is a new settings file, not a new program. The examples
include two invented I/O lists laid out very differently (one in English on one sheet; one in French, one sheet
per area, merged title cells, range and rack/slot in one cell): the same checker reads both, through settings only.

**Rules, not guesswork.** Every check and every test step comes from a written rule. The same input
always gives the same result, and every result says which rule produced it. The tools use no AI when
they run, nothing is sent over the internet, and the client's files are never changed.

| Tool | Reads | Writes |
| --- | --- | --- |
| [I/O checker](docs/io-checker.md) | I/O list (Excel), card layout, P&ID tag list | Check report: findings by severity, a marked copy of the list |
| [Test generator](docs/test-generator.md) | Cause & effect matrix (Excel), I/O list | FAT / SAT test procedure in Excel, English, French or both |
| [P&ID extractor](docs/pid-extractor.md) | P&ID drawings (PDF, searchable or scanned) | P&ID tag list, review sheet, marked copy of each drawing |
| [Plant dashboard](docs/plant-dashboard.md) | Live values over OPC UA (read-only), I/O list | Local web page: values, quality, alarms, 24-hour trends |

All four tools run on a Windows laptop, from the command line or from one window with a tab per tool.

![The window: plant dashboard tab](images/window-plant-dashboard-tab.png)

## What a result looks like

**Test procedure.** Each step gives the value to inject in engineering units and in mA, with its terminal
address; the expected state of every output (`DO = 0` on a trip, fail-safe), its feedback, the acceptance
criterion, and the operator screen checks. A matrix with a critical error gives a procedure marked
*DRAFT - NOT FOR EXECUTION*, with the affected tests blocked.

![FAT procedure: cover and test list](images/fat-cover-and-test-list.png)

![FAT procedure: sensor fault steps on a 2oo3 SIL 2 trip](images/fat-steps-sensor-faults.png)

**Plant dashboard.** Values by area and loop, each judged (good, bad quality, stale, out of range, not
found), alarms worked out from the I/O list limits, and differences between the server and the I/O list.

![Plant dashboard on the invented plant](images/plant-dashboard.png)

**P&ID extractor.** Every reading gets one result: certain, doubtful or excluded. Only certain tags go into
the list; the rest is shown on a marked copy of the drawing, so nothing is dropped silently.

![P&ID extractor: how it works](images/pid-extractor-how-it-works.png)

## Examples

[`examples/`](examples/) holds a complete invented project, an invented water treatment plant, and what the
tools produced from it:

- `input/`: an I/O list with 11 deliberate errors and 3 traps (correct rows that look wrong), its card layout,
  a cause & effect matrix with 13 answer-key cases, and 5 P&ID drawings (4 P&IDs and a legend sheet) with traps
- `input/contractor_b/`: a second contractor's I/O list in French (10 errors, 4 traps), its card layout, and
  the settings file that fits it
- `output/`: the I/O check reports for both lists, the FAT procedure, the extracted P&ID tag list and the
  marked drawings

Each tool is tested against a written answer key for these files: every injected error must be found, and
nothing else may be reported. A deliberate fault in the code must make the tests fail.

## Standards the rules follow

IEC 61131-3, IEC 61511 / IEC 61508 (functional safety), IEC 62443 (OT security: the dashboard is read-only,
local, signs and encrypts its OPC UA connection and logs in with a read-only account), EN 62682 (alarm management), ISA-5.1 (tags and symbols),
NAMUR NE 43 (signal fault limits).

## Limits

The tools support engineers; they do not replace them. A generated test procedure is a draft to review and
approve, and it is not a safety validation under IEC 61511. The dashboard is information only: it is not an
operator screen and not the alarm system of record. Safety functions (SIS, trips, interlocks) always need
independent verification.

## Status and contact

The tools are working and tested on invented data (about 440 automatic tests). The plant dashboard has been
tested against an OPC UA simulator with Siemens-style node names; a test on a real controller is next. The source code is private.
Demonstrations and pilot projects on your own data are possible on request: open an issue in this
repository to get in touch.

Cheat sheets: [I/O checker](docs/cheat-sheets/io-checker.pdf), [test generator](docs/cheat-sheets/test-generator.pdf),
[P&ID extractor](docs/cheat-sheets/pid-extractor.pdf), [plant dashboard](docs/cheat-sheets/plant-dashboard.pdf).

See [LICENSE.md](LICENSE.md). All example data is invented.
