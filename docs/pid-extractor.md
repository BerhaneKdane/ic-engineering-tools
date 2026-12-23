# P&ID extractor

Reads the instrument tags from P&ID drawings in PDF and writes the P&ID tag list the I/O checker compares
with the I/O list (rules E1-E3). Searchable drawings are read directly; scanned drawings are read by
Tesseract OCR on the same computer, so drawings are never sent anywhere.

![How it works](../images/pid-extractor-how-it-works.png)

![The window: P&ID tags tab](../images/window-pid-tab.png)

| Rules | What they do |
| --- | --- |
| X1-X6, reading | Full tags, tags split over a bubble (letters with the loop number below), tags split over two lines; the title block, revision table and notes are never read; line numbers, equipment tags and drawing references are listed as excluded |
| P1-P6, judging | Certain only when read cleanly and matching the project tag pattern; on scans, only when two readings agree with enough confidence; look-alike characters (0/O, 1/I, 5/S, 8/B) make a reading doubtful, with the corrected tag suggested; incomplete bubbles are doubtful; a tag on several drawings is one row; local instruments (gauges, sight glasses) are marked as needing no I/O |

**What comes out:** the P&ID tag list in the project's own format, a Review sheet with every reading, its
result and the reason, and a marked copy of each drawing: green = certain, orange = doubtful,
grey = not an instrument. An instrument with no box on the marked copy was not read: the extractor does not
promise to find every tag on a scan, and says so.

Example: [`examples/output/marked_drawings/`](../examples/output/marked_drawings/) and
[`PID_Tag_List_extracted.xlsx`](../examples/output/PID_Tag_List_extracted.xlsx), from the drawings in
[`examples/input/PIDs/`](../examples/input/PIDs/).
