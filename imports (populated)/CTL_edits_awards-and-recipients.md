# dotCMS edits — awards, grants, and past recipients

## Import (updates existing records by `Identifier`)

- `CTL_Activity_update_corrections.csv` — 65 CtlActivity records
- `CTL_Personnel_update_recipients-and-departments.csv` — 25 CtlPersonnel records

## Manual edits (not covered by the CSVs)

| Record | Change |
|---|---|
| CtlPersonnel: AJ Fallon-Korb (`Other`, `1f8a49c5`) | Delete. This is a duplicate of the `Recipient` record. |
| CtlActivity: Adjunct Development Day - 2026 `1fc5b035` | `sessiontimeblockdefinitions`: Sessions 5–7 read `am`; change to `1:00-1:50pm`, `2:00-2:50pm`, `3:00-3:50pm`. Left out of the CSV because of its Key-Value and session-relationship fields. |
| CtlPersonnel: Bridget Hier | Check `emailCortlandEdu` (currently `bridget.heir@cortland.edu`). |

## Needs confirmation (FDC)

- **Unknown honors:** Rhiannon Maton, Jacob Hall, Brittany Adams, Emily Gilbert, Danica Savonick, Hollis Miller, Casey Pennington, Laura Eierman, Danielle Bouchard-Bihr, Christine Uliassi and Gillian Mertens are listed as past recipients, but no CTL/FDC award was found for them. Link an honor and set `affiliations` to `Recipient` once confirmed.
- **Brooks Dedicated Teacher's year:** Laura Gathagan is linked to the Fall 2025 record. If her award came from the October 2024 nomination cycle, move the link to the Fall 2024 record and delete the Fall 2025 record.
- **Site IDs:** CtlActivity records sit under four `host1` values (`9dfcddfa…`, `57fa766b…`, `995676fd…`, `c8c6a798…`). Confirm the listing pages pull from all of them.

## Don't import

- `CTL_Activity_import_past-award-recipients.csv`: placeholder records, replaced by `CTL_Activity_import_past-awards-2022-2025.csv` (already imported).
- `CTL_Activity_update_teaching-innovation-2026-rename.csv`: replaced by `CTL_Activity_update_corrections.csv`.
