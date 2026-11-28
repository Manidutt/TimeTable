# UIT Faculty Timetable Dashboard

Even Semester AY 2026-27 (Semester IV and VI), Unitedworld Institute of Technology, Karnavati University.

## Open it
Double-click `index.html`. It is a single self-contained page (data, styles, script and logos are inside it) and works offline in any modern browser. Fonts load from Google Fonts when online.

## What it does
- Faculty, Batch and Room views, each with a weekly 07:35–17:30 timetable and free windows
- Homepage stats for the day: most/least occupied faculty, busiest periods, free-now, free-faculty finder
- Substitute finder: click a lecture to see free faculty who already teach that batch, with a copy-ready adjustment note
- Room allotment editor (saved in the browser), room timetables and room clash warnings
- Colour-coded subject + batch, dark/light switch, sunrise logo loader

## Folder contents
- `index.html` – the dashboard
- `data/timetable_data.json` – faculty and batch schedules used by the page
- `data/parsed_entries.json` – raw entries parsed from the 34 timetable PDFs, with the faculty code → name map
- `scripts/` – Python used to rebuild the data from the PDFs (needs `pdfplumber`):
  1. `dump.py` – reads the PDFs in `src/` into `raw.json`
  2. `parse.py` – extracts faculty, subject, batch and period entries
  3. `merge2.py` – merges combined sections and builds the page data
  Paths inside the scripts point to the original working folders; adjust them before re-running.
- `assets/` – logo images used by the loader (already embedded in `index.html`)

## Notes
- The PDFs leave "Lecture Hall" blank, so rooms come from the allotment you enter in the Rooms tab.
- Two double-bookings found in the source PDFs are flagged on the homepage.
