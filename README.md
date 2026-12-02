# AI Jobs Market 2025–2026 — Power BI Project (Microsoft Fabric Git Ready)

3-page executive Power BI report (`Market Pulse`, `Compensation & Geo`, `Roles & Skills`) generated with `powerbpy` using the PBIP/PBIR + TMDL format.

## Structure
- `AI_Jobs_Market_2025_2026_Dashboard.pbip` — Power BI Project entry point
- `AI_Jobs_Market_2025_2026_Dashboard.SemanticModel/` — TMDL star-schema model (5 tables, 4 relationships, 24 DAX measures)
- `AI_Jobs_Market_2025_2026_Dashboard.Report/` — PBIR 3-page report definitions, custom theme, and canvas backgrounds
- `ai_jobs_data/` — Cleaned star-schema CSV datasets consumed via static HTTPS `Web.Contents` URLs for zero-gateway Fabric cloud refresh

## Connect in Microsoft Fabric / Power BI Online
1. Open your **Microsoft Fabric** workspace (`app.powerbi.com`).
2. Go to **Workspace settings → Git integration** → select **GitHub**.
3. Connect to `https://github.com/gopikahk2004-collab/aijob`, branch **`main`**, Git folder **`/`**.
4. Click **Sync** (or **Source control → Update all**).
5. Open the synced `AI_Jobs_Market_2025_2026_Dashboard` semantic model **Settings → Data source credentials** and confirm **Anonymous** access for the `raw.githubusercontent.com` web sources, then click **Refresh now**.
