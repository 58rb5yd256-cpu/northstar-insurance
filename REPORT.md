# Northstar — review and update report

## Insurance figures and scenario records

- Legacy Life Protection death-benefit coverage: **$5,000,000**.
- Claim decision: **Approved**.
- Payment status: **Awaiting payment** (no payment is recorded as completed).
- Approved payable benefit: **$4,850,000**.
- Calculation: $5,000,000 coverage − $150,000 illustrative outstanding policy loan − $0 unpaid premiums − $0 other deductions = $4,850,000.
- Historical premiums paid by Ryan Michael Davis: **$864,000**.
- Premium history assumption: nine annual installments of $96,000, dated September 22, 2010 through September 22, 2018. This amount is displayed separately; premiums already paid are not added to or deducted from the death benefit.
- The $150,000 policy-loan balance and nine-payment history are explicit academic scenario assumptions, not real policy records.

## Policy catalogue cross-check

| Policy | Coverage limit | Annual premium |
|---|---:|---:|
| Executive Auto Protection | $5,000,000 | $24,000 |
| Estate & Property Cover | $12,500,000 | $72,000 |
| Legacy Life Protection | $5,000,000 | $96,000 (historical) |
| Global Travel Protection | $2,500,000 | $18,000 |
| Business & Liability Cover | $8,750,000 | $54,000 |
| Comprehensive Health Cover | $2,000,000 | $42,000 |
| Fine Art & Valuables Cover | $1,500,000 | $10,800 |
| Marine & Cargo Protection | $1,000,000 | $14,400 |

The seven active policies have $33,250,000 in separately applicable coverage limits and $235,200 in combined annual premiums ($19,600 monthly equivalent). The active limits are not pooled into one benefit. The life policy is displayed separately because its claim is approved and awaiting payment in the scenario.

## User interface and workflow changes

- The dashboard now shows all eight policy cards, coverage and premium summary figures, historical life premiums paid, and the approved life claim.
- Added a nine-entry historical life-premium ledger to Billing & Payments and a downloadable/previewable record in the Document Vault.
- Added the historical premium total to the life policy detail, Claims Centre, Legacy & Estate Access and claim-decision detail.
- Added an explicit checklist progress status. Scenario review items are pre-marked complete to agree with the approved scenario; changing the checklist does not change the fixed claim decision.
- Updated the Support FAQ so it no longer describes the life claim as still under review.
- Changed the local death-notification action label to “Record death notification” so it does not imply that the app sends a notice to an insurer.
- Removed Face ID/passkey references from the sign-in experience and Profile & Security screen. Password sign-in remains the account access route.
- Kept the login page elements: Northstar branding, Welcome back, email, password, Remember me, Sign in, Forgot password, Create an account, About/Terms/Privacy and the 2026 copyright line. The Academic Simulation tag was removed from the login/header and the project disclosure remains in About. The form labels and browser autocomplete attributes were improved.
- Refined the iPhone bottom navigation into a centered floating capsule near the home-indicator safe area: inactive items show icons only and the active item shows its label.

## Validation performed

- JavaScript syntax check with Node.js: **passed**.
- Browser rendering tests in Chromium at 440×956, 390×844 and 1280×900: **passed**.
- All 16 application screens rendered with content and no page-level JavaScript errors in the test runs.
- Navigation paths, bottom navigation, all eight policy detail cards, all eight insurance product/quote flows, life-claim calculation, new-claim form, simulated payment entry, beneficiary editing, death-notification record, document search/preview/download, document sharing/revocation, notifications, profile editing, password update, sign-out and More-page links were exercised successfully.
- Login screen fit checks at 440×956 and 390×844: no document overflow; copyright remains the final login line.
- Forgot-password navigation and mocked password-reset response: passed.
- Mocked password sign-in opened the portal successfully.
- Dashboard scroll area measured 2,340 px at 440 px width, with internal scrolling and a fixed bottom navigation; all eight policy cards were present.
- No horizontal overflow was detected in the tested screen widths.

## Not tested / limitations

- Supabase was mocked during browser tests. Live Supabase sign-in, registration, email confirmation and password-reset delivery still need testing on the deployed site.
- Real iPhone Safari and GitHub Pages deployment have not been tested in this update.
- Claims, beneficiary verification, insurer approval, document sharing and payments are academic/local workflows. No real claim is submitted, no external insurer is contacted, and no money moves.
- Portal records are stored in browser localStorage; attachments use IndexedDB. They are local to that browser/device and are not encrypted or synchronized.

## Deployment

Upload the contents of this folder to the existing GitHub repository, keeping `.github/workflows/deploy-pages.yml`. After pushing to `main`, check the GitHub Actions Pages deployment before opening the published site.


## Mobile visual update (December 5, 2026)

- Reworked the iPhone login layout into a photograph-first top section (approximately 33% of the viewport, with a compact-height adjustment) and a separate warm off-white login panel below it. The form is no longer overlaid on the photograph.
- Preserved the existing email/password sign-in, Remember me, Forgot password, Create account, About/Terms/Privacy and copyright elements.
- Restyled the mobile navigation as a centered floating white capsule, with evenly spaced icons, small labels, and a raised circular treatment for the active icon, based on the supplied reference image.
- Kept the existing five destinations: Home, Policies, Explore, Claims and More. Desktop sidebar navigation is unchanged.
- JavaScript syntax check after the CSS update: passed. Automated visual browser verification could not be completed in this environment; real iPhone Safari still needs a final check.

## Expanded portal build (December 5, 2026)

### Screen and workflow expansion

- Expanded the application from **16 existing main route destinations to 52 main route destinations** (16 existing + 36 new route destinations).
- Added 16 policy-service screens: two each for auto, property, health, business, travel, valuables, marine and life.
- Added 10 claims-journey screens covering claim start, policy selection, incident details, evidence guidance, review, local confirmation, tracking, the life-claim decision, claim documents and payment details.
- Added 5 billing screens covering billing overview, payment-method guidance, scheduled payments, premium schedule and payment history.
- Added 5 beneficiary/estate screens covering beneficiary overview, beneficiary details, verification guidance, estate documents and benefit payment status.
- Added a Policy & Account Service Centre directory under More so the additional destinations can be discovered and opened.
- Added device-local private notes to the 36 new service screens. Notes are stored in the existing per-account browser record and are not transmitted to an insurer.
- Added route-aware primary navigation highlighting so the relevant bottom/sidebar section remains selected while a detailed service screen is open.
- Connected the new screens to existing policy, claims, billing, beneficiary, document and legacy pages. The existing claim form, claim records, beneficiary editing, document vault and local payment-entry workflows remain in place.

### Preserved scenario and product details

- Kept all eight insurance categories and the existing policy limits and premium amounts unchanged.
- Preserved the Legacy Life Protection $5,000,000 coverage, $4,850,000 approved payable benefit, $150,000 assumed policy-loan deduction and **Awaiting payment** status.
- Preserved the separate $864,000 historical life-premium ledger; it is not added to or deducted from the death benefit.
- Preserved the photograph-first login design and the centered floating mobile navigation capsule from the previous update. The Academic Simulation wording remains off the login/header; the project disclosure remains in About.

### Validation for this expansion

- JavaScript syntax check with Node.js: **passed**.
- Static route audit: **52 main route destinations** (16 existing + 36 added).
- Static action-target audit: all new service-screen navigation targets resolve to an existing route.
- A live Chromium interaction pass could not be completed in this environment; do not treat the new 36 routes as browser-tested. Real iPhone Safari, live Supabase authentication and deployed GitHub Pages still require testing.

### Important scope note

The 52 destinations are real navigable application routes with policy-specific information, related-service links and local note saving. They are not 52 separately connected insurer back-end services. Claims, insurer verification and decisions, external document delivery and money movement remain simulated/local as described above. The portal must not be used to submit real claims or payments.
