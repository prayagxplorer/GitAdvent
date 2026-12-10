# GitAdvent deploy mirror

This fork only exists so Vercel can deploy GitAdvent (Vercel can't connect to a
collaborator's personal repo). **Push code to https://github.com/Ashutosh-2109/GitAdvent.**

- `main` is force-synced from upstream `main` every ~10 min by `.github/workflows/sync-upstream.yml`.
- Vercel production (https://gitadvent-api.vercel.app, https://gitadvent-ui.vercel.app) deploys from `main`.
- Need it live now? Actions → "Sync from upstream" → Run workflow.
