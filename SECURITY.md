# Security Policy

## Supported Versions

Active fixes and security updates are applied to the `main` branch and deployed via GitHub Actions and Vercel.

## Sensitive Assets & Credential Rules

This repository integrates with **Google Earth Engine**, **Supabase**, and **Vercel**. Contributors must strictly protect the following:

* **Never commit credentials**: `.env`, `frontend/.env.local`, `*service_account*.json`, `igneous-*.json`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, and `GEE_SERVICE_ACCOUNT_KEY` must never be committed to git or posted in issues/PRs.
* **Server-side only writes**: `SUPABASE_SERVICE_ROLE_KEY` is restricted to GitHub Actions and server-side publishing (`scripts/realtime/publish_supabase.py`). Never expose it via `NEXT_PUBLIC_*` environment variables.
* **Row-Level Security (RLS)**: All application tables in Supabase `public` enforce RLS with read-only (`SELECT`) access for `anon`/`authenticated` and write access restricted to `service_role`.

## Reporting a Vulnerability or Leaked Secret

If you discover a security vulnerability, misconfigured RLS policy, or accidentally committed credential:

1. **Do not** open a public GitHub issue describing an exploitable vulnerability or containing leaked keys.
2. Contact the maintainers privately:
   * **Project Owner:** `rajnandinikadam221@gmail.com`
   * **Main Developer:** Satwik K. Udupi (`@Satwik-1234`)
3. Include steps to reproduce or the affected file/commit SHA. If a credential was exposed, rotate it immediately in Google Cloud IAM or the Supabase Dashboard before contacting us.
