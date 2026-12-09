# CiviLion Home (Dubai)

The CiviLion Technical Services LLC copy of Civilion Home. This repo holds no app code: every hour
`.github/workflows/deploy.yml` takes the shared code from
[civilionhome-web/civilion-home](https://github.com/civilionhome-web/civilion-home), builds it with
`VITE_COMPANY=dubai` (AED, 5% VAT, UAE time, CiviLion letterhead) against the **Dubai** Supabase
project, and publishes it here on GitHub Pages. Kerala and Dubai never share a database.

- `assets/logo.png`: CiviLion logo (the workflow makes the app icons from it)
- `assets/manifest.webmanifest`: app name shown when installed on a phone

One-time setup: Settings → Pages → Source "GitHub Actions", and the secrets listed at the top of the workflow.
