# Northstar Private Insurance Group

Northstar is a premium, mobile-responsive academic insurance portal prototype with 52 main route destinations: 16 core portal pages and 36 detailed policy, claims, billing and beneficiary/estate service pages.

## Run locally

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. Internet access is needed for the Supabase authentication library and remote photos.

## Deploy

Push the contents of this folder to the existing GitHub repository's `main` branch with GitHub Pages configured to use **GitHub Actions**. The included `.github/workflows/deploy-pages.yml` workflow publishes the site.

In Supabase → Authentication → URL Configuration, set the Site URL and add the exact published URL to Redirect URLs for email confirmation and password reset.

## Architecture and limitations

- Supabase is used for account authentication only.
- Policies, claims, beneficiaries, profile details, quotes, notifications, checklists and payment entries are stored in browser localStorage, per account.
- Claim attachments use IndexedDB.
- The 36 additional service pages include related navigation and device-local private notes. Notes are stored in the browser and are not sent to an insurer.
- Local records are not encrypted and do not sync between devices.
- The portal uses email and password sign-in only; two-factor authentication is not integrated.
- Claim submission, identity verification, insurer decisions, external sharing and payment processing are not connected to real services.

## Academic insurance scenario

The Ryan Michael Davis / Eleanor Kyrah Davis life-insurance scenario shows a **$5,000,000** death-benefit coverage limit and an **approved $4,850,000 payable benefit awaiting payment**. The sample calculation deducts an assumed $150,000 policy loan, with no unpaid premiums or other deductions.

The scenario also shows **$864,000 in historical life premiums paid**, based on nine assumed annual installments of $96,000 from September 2010 through September 2018. This premium history is separate from the death benefit. These people, policy terms, payment entries, amounts and claim outcomes are academic sample data only. No real entitlement or payment is represented.
