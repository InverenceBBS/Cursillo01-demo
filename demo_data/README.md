# Demo Data - ACME Bank Data Pipeline

These files are **synthetic anonymized data** for workshop demonstration purposes.
They mirror the structure of real periodic data deliveries from a banking client.

## Files

### digital_activity.xlsx
- **Sheet "Total"**: Daily digital campaign performance
- Columns: campaign name, discipline, product, date, site, impressions, clicks
- ~800 rows

### signatures_history.xlsx
- **Multiple sheets** (Signatures 2022-2026): Daily signature counts by platform (Web, HTML, iOS, Android)
- **Promotions**: Historical promotions reference table
- **Active Offices**: Daily count of active office locations
- Note: Not all sheets should be loaded completely - selective ingestion required

### segmented_promos.csv
- Analytics export with **non-standard format**: comment headers, multi-level column headers, multiple data sections
- Contains age and gender breakdowns of form completions
- Requires special parsing (skip comment lines, handle section breaks)

## Task

Build an automated pipeline that:
1. Reads these files into a SQLite database
2. Handles the different formats and partial-loading requirements
3. Validates data completeness and consistency
4. Produces a diagnostic summary
