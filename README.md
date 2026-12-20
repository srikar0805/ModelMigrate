# ModelMigrate

ModelMigrate helps move a Tabular model (`.bim`) to a Microsoft Fabric semantic model without losing its original business-facing names.

It works in four steps:

1. Rename tables and columns by stripping spaces and a few special characters, so the names are easier to recreate on the Fabric side.
2. Record every rename in a change log (CSV).
3. Build or update the Fabric semantic model using the shortened names.
4. Use the change log to restore the original names, then copy hierarchies back from the original model.

This cuts the manual rework of moving a Tabular model to Fabric.

**A note on names:** the scripts, API routes and output files are called "encrypt" and "decrypt" for historical reasons. Nothing is encrypted. Names are sanitized, and the change log is what makes the renaming reversible. Do not use this to hide or protect model content.

## How it was built

Srikar Kolli wrote the four Python scripts at the repository root (`Encrypt.py`, `Decrypt.py`, `Relations.py`, `FixRelations.py`) in August 2024. The FastAPI backend and React frontend that wrap the same logic were built with AI coding tools in January 2026.

## Repository structure

- `Encrypt.py`: renames table and column names and writes a CSV change log.
- `Decrypt.py`: restores names from the log and copies hierarchies from the original model.
- `Relations.py`: extracts relationship metadata to CSV.
- `FixRelations.py`: propagates data types across the relationship graph and writes a corrected CSV.
- `backend/`: FastAPI service exposing the rename (`/api/encrypt`) and restore (`/api/decrypt`) endpoints.
- `frontend/`: React and Vite UI for uploading files and downloading the results.

## Prerequisites

- Python 3.10+
- Node.js 18+ and npm (for the frontend)
- A source Tabular model file (for example `Original.bim`)
- Tabular Editor and access to a Fabric workspace
- Optional: ALM Toolkit for transferring measures and relationships

## What the renaming does

Spaces and special characters in Tabular names can cause friction when the same tables are recreated on the Fabric side. ModelMigrate removes every run of these characters from table and column names:

- `[ ().+{}]+` (spaces, parentheses, dots, plus signs and braces)

Measures are skipped. Every rename is written to the change log so it can be reversed later.

## End-to-end workflow

1. Back up your original model.
2. Run the rename step to produce:
   - a renamed model file (`Encrypted.bim`) for the Fabric-side work
   - a change log (`changes_log.csv`) for restoring names
3. Create or prepare the Fabric-side tables and shortcuts to match the renamed names.
4. Build the semantic model in Fabric from those tables.
5. Export or save that model as `.bim`.
6. Run the restore step with:
   - the migrated, renamed `.bim`
   - the change log
   - the original `.bim` (for copying hierarchies)
7. Use ALM Toolkit to transfer measures and relationships if needed.
8. Validate in Tabular Editor and deploy as a new semantic model.
9. Refresh and test in Power BI.

## Option A: use the web app (recommended)

### 1. Start the backend (FastAPI)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload --port 8000
```

API base URL: `http://localhost:8000`

### 2. Start the frontend (React)

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on Vite's default URL (usually `http://localhost:5173`).

### 3. Use the UI

1. Step 1: upload the original `.bim` and download `Encrypted.bim` (the renamed model) and `changes_log.csv`.
2. Step 2: do the migration work in Tabular Editor and Fabric.
3. Step 3: upload the migrated renamed model, the change log and the original model, then download `Restored_Model.bim`.

## Option B: run the Python scripts directly

The root scripts use hard-coded file names. Update the path constants inside each script before running it.

### Rename

Edit in `Encrypt.py`:

- `file_path` (input and output BIM path)
- `csv_path` (change log output)

```bash
python Encrypt.py
```

### Restore

Edit in `Decrypt.py`:

- `log_file_path`
- `bim_file_path`
- `output_bim_file_path`
- `source_bim_file_path`

```bash
python Decrypt.py
```

### Relationship helpers

`Relations.py`

- Reads relationship info from a model file and writes `Tabular_Relationships.csv`.
- Note: `json_file_path` currently points to `Original.cim`; change it to your `.bim` file.

`FixRelations.py`

- Reads the relationship CSV and normalizes data types across connected parts of the relationship graph.
- Writes `CorrectedRelations.csv`.

```bash
python Relations.py
python FixRelations.py
```

## API reference

### `GET /`

Health check.

### `POST /api/encrypt` (rename)

Request (multipart):

- `file`: `.bim` file

Response JSON:

- `modified_bim`: the renamed model JSON
- `changes_log_csv`: the change log as a CSV string

### `POST /api/decrypt` (restore)

Request (multipart):

- `encrypted_file`: the migrated, renamed `.bim`
- `log_file`: the CSV change log
- `original_file`: the original `.bim`

Response JSON:

- The restored model JSON

## Notes and limitations

- Measures are skipped during renaming.
- Restoring sets names and data types back for the columns found in the log.
- Hierarchies are copied from the original model into matching tables.
- Measures and relationships are expected to be transferred separately (for example with ALM Toolkit).
- Duplicate source-column mappings can still cause conflicts and should be fixed upstream.
- Fabric may enforce stricter relationship data type compatibility than Tabular.

## Troubleshooting

- `422` or `500` from the API:
  - Make sure the `.bim` file is valid JSON.
  - Make sure all three files are uploaded for the restore step.
- CORS or frontend request issues:
  - Confirm the backend is running on `localhost:8000`.
- Empty or incorrect restore:
  - Check the `Table Name`, `Before`, `After` and `Data Type` columns in the CSV.
  - Make sure the log came from the same renamed model you are restoring.

## Development notes

- Backend tests: `backend/test_services.py`
- Frontend scripts:
  - `npm run dev`
  - `npm run build`
  - `npm run lint`

## Future improvements

- Turn the root scripts' hard-coded paths into command-line arguments.
- Validate the change log before restoring.
- Add integration tests for the API and frontend flow.
- Handle columns that sanitize to the same name in a deterministic way.
