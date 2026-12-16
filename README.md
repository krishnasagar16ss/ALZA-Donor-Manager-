# ALZA ORG Donor Manager

A browser-based donor data import and allocation workspace for ALZA ORG.

## Current starter features
- Import multiple XLSX, XLS, CSV and text-based PDF files.
- Extract and review donor name, phone, email, amount, previous BA and date fields.
- Auto-detect common column headings and allow manual column mapping.
- Normalize Indian 10-digit phone numbers to a consistent `91...` phone key.
- Export the reviewed donor list and excluded/duplicate list as Excel files.
- Supabase email/password sign-in and administrator associate lookup.
- Uses the existing ALZA ORG Supabase project and the `dm_*` donor-manager tables.
- Calls the atomic `dm_allocate_donors` RPC for allocation.

## Run locally
This is a static web app. Open `index.html` from a local static server (recommended) or deploy the repository using GitHub Pages / Netlify.

## Supabase connection
On first launch, open **Settings** and enter:
1. Project URL from Supabase Project Settings → API.
2. The project's publishable key (or legacy anon key).

The key is intended for browser use. **Never enter a service-role key or secret key.**

The selected backend is the existing project `sqgymglyshbyqhlnmxlj`. The donor manager uses separate `dm_*` tables; existing Daily Planner tables are not used by this app.

## Required account setup
- Create users in Supabase Auth.
- Add a matching row in `public.dm_profiles` for each user.
- Set administrator authorization in the user's **app_metadata** claim: `donor_role = admin`. A profile role alone does not satisfy the database JWT admin check.
- Refresh the user's session after changing app_metadata so the JWT contains the updated claim.
- Associate profiles should use role `associate` and active = true.

## Important limitations in this starter
- Scanned/image-only PDFs need OCR; the current PDF parser extracts selectable PDF text only.
- Google Sheets are imported by downloading the sheet as XLSX/CSV first.
- This first version keeps the import review set in browser memory. It does not yet upload original files to Supabase Storage or persist every source row into `dm_sources` / `dm_donor_records`.
- Allocation currently creates/updates donor master records and calls the database allocation RPC. Validate your RLS policies and test with a non-production associate before using live donor records.
- WhatsApp attachment sharing is not yet wired into this initial build. The exported Excel can be shared from the Android share sheet after download; browser support varies.
- No service-role credentials are used in the frontend.

## Deployment
For GitHub Pages: Repository Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
