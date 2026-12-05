# Northstar Private Insurance Group (academic simulation)

## Run locally
    python3 -m http.server 8000
Open http://localhost:8000. Internet access is needed for Supabase and images.

## Deploy
Push to `main` on GitHub with Pages set to "GitHub Actions"; the included workflow publishes.
In Supabase > Authentication > URL Configuration, set the Site URL and add the exact published URL to Redirect URLs
(needed for email confirmation and password reset).

## Architecture
Supabase: authentication only. Records: localStorage, per account id. Claim attachments: IndexedDB. Neither is encrypted.

## Not available (needs external services)
Sending claims, quotes or notices; payments; identity verification; Face ID/passkeys; two-factor; remote sharing; staffed support.
