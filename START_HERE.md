# Run the integrated WP1 application

1. Install Node.js 22 or newer. Extract this ZIP and open PowerShell inside `IAA-WP1-Fullstack`, beside `package.json`.
2. Copy your existing working `.env` into this folder, or copy `.env.example` to `.env` and replace the password placeholders with your working Neon credentials. Keep both `DATABASE_URL` (pooled runtime) and `MIGRATION_DATABASE_URL` (direct owner connection). If omitted, setup prompts for the database URL and derives the direct Neon hostname. Do not paste credentials into browser files.
3. Run:

```powershell
npm ci
npm run setup
npm run dev
```

Setup applies internal database updates, creates the first administrator if needed, and imports the seven CSVs into PostgreSQL. It does not require you to run SQL. Choose your administrator email and a password of at least 12 characters. Existing administrators and passwords are retained; an existing global administrator without a local password can initialize local sign-in once.

Open **http://localhost:3000/** for the WP1 dashboard. Public data does not require login. Use **http://localhost:3000/backend/** for administration.

The dashboard reads `/api/v1/wp1/dashboard/*`. Its project cards, filters, source values, map coordinates, counts, details and comparisons all come from those APIs. If the database is unavailable, it shows an error instead of sample data.

To update the supplied data:

```powershell
npm run data:import
```

This re-reads your edited server-side files in `data/wp1-source/`. Unchanged files are skipped. Click Refresh data in WP1 after import.

For a local production run:

```powershell
npm run build
npm start
```

For Render/Vercel, follow docs/DEPLOYMENT_WP1.md. Do not run setup automatically during a public web request or commit `.env` to Git.

Troubleshooting:

- 28P01: the database credentials are invalid. Use the connection that already passed your database check.
- Permission denied: setup needs a direct owner connection with access to the application schemas and PostGIS installation. It does not modify the managed `auth` schema.
- Migration checksum mismatch: stop and retain the error; do not delete the tracker or rewrite old applied files.
- Empty dashboard before setup: run `npm run setup` against the same database used by the server.
- Boundary map unavailable: the India reference geometry is fetched from the Esri India boundary service. Optional satellite imagery uses Esri World Imagery. A failed boundary or marker request does not replace database records with sample data; tables remain usable when the marker API is unavailable.

## All-datasets update

- The source datasets returned by the backend appear in the map legend and location information panel, including datasets with no coordinates.
- Select **View data** to open all original columns in the paginated table. Use **Explore data**, **Location profile**, or **Data catalogue** in the main navigation.
- All themes are expanded initially. New themes returned by the backend are included automatically.
- Zero matching records do not hide a dataset. Open it and choose **View this dataset across all locations and periods** to clear coverage filters explicitly. National estimates remain national; they are not presented as district observations.
- Clicking the map retains access to all categories. Only records with supplied coordinates are treated as nearby.
- Counts, values, source fields and records come from the backend APIs; the frontend has no sample-data fallback.
- Additional data must be imported into the backend before the portal can display it. This update does not create missing measurements or coordinates.

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
notepad .env
npm ci
npm run setup
npm run dev
```

If you already have a working `.env`, retain it instead of overwriting it. Use `npm run data:import` to update records in an already configured database.

Validation commands:

```powershell
npm run verify
npm run test:dataset-ui
```

The focused dataset tests use isolated API fixtures only; test fixtures are never loaded by the production frontend.
