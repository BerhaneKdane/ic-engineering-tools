# I/O checker

Checks an instrument I/O list before it goes to the panel builder, the programmer or the client: 37 rules in
five groups, each with a severity (Critical, Major, Minor) that a project can change or switch off.

| Group | Rules | What is checked |
| --- | --- | --- |
| A, structure | A1-A4 | Mandatory columns present and filled, one signal per row, numbers where numbers belong |
| B, tags | B1-B7 | Tag pattern, duplicates, instrument letters (ISA-5.1), loop consistency, descriptions, redundancy suffixes |
| C, hardware | C1-C12 | Signal type, rack / slot / channel against the card layout, double-used channels, redundant instruments on separate hardware, spare channels, safety and control signals on cards of their own kind, intrinsic safety, loop powering |
| D, ranges and alarms | D1-D10 | Ranges present and in order, units allowed and spelled the standard way, plausible ranges, alarm limits in order and inside the range, trips beyond the alarm on the same side |
| E, drawings | E1-E4 | Every I/O tag on a P&ID and every P&ID instrument in the list, P&ID references, loop typicals |

**Fitting a client.** Column names, title rows, values written in the client's own way ("AI 4-20mA HART"
means AI), several fields in one cell (CP-101/R1/S04/CH07), spare rows, deleted rows, tag formats and units
are all project settings, and so are lists split over several sheets (one per area), two header rows and merged
title cells; each finding names its sheet and row. On the invented client-style list, settings for the columns only give about 89
findings, mostly false alarms; the full client settings give the 11 real errors and nothing else. A second, French contractor list with a
completely different layout gives its 10 real errors and nothing else, again from a settings file alone.

**The report** (Excel, English, French or both): a summary with counts by severity and by rule, the
findings with filters, a marked copy of the client's sheet (each faulty row and cell coloured, the client's
file untouched), and every setting used, so a check can be traced and repeated.

Example: [`examples/output/IO_List_check_report.xlsx`](../examples/output/IO_List_check_report.xlsx), from
[`examples/input/IO_List.xlsx`](../examples/input/IO_List.xlsx); and
[`examples/output/contractor_b/Liste_ES_check_report.xlsx`](../examples/output/contractor_b/Liste_ES_check_report.xlsx), from
[`examples/input/contractor_b/Liste_ES.xlsx`](../examples/input/contractor_b/Liste_ES.xlsx) with
[its settings](../examples/input/contractor_b/contractor_b_settings.yaml).
