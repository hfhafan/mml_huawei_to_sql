# How MML to DB Uploader thinks

A description of the steps, without the source code.

## 1. Find the files

| Name pattern | Content |
|---|---|
| `LST CELL_*.txt` | Cell settings, the main table |
| `LST PDSCHCFG_*.txt` | Reference signal power per cell |
| `LST CELLDLPCPDSCHPA_*.txt` | Downlink power control per cell |
| `LST SECTORSPLITCELL_*.txt` | Cells that belong to a split sector |
| `LST SECTORSPLITGROUP_*.txt` | Split sector groups |
| `DSP VSWR_*.txt` | Measured VSWR per antenna port |
| `DSP RETSUBUNIT_*.txt` | Electrical tilt units |

The app shows the number of files found per pattern before anything is uploaded.

## 2. Combine
`LST CELL` is the base. Power and sector split tables are added to it per cell, so one row holds everything about that cell.

## 3. Load
- Rows go in batches in one transaction each.
- An existing row is updated, a new one is added.
- A failed batch is tried again row by row. Good rows still go in, and the log names the site of the bad one.

## 4. Show
Progress and log are visible while it runs, and the window stays usable because the work runs beside it.
