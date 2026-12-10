# Zeren café and catering refresh

Approved plan: `.lovable/plan/zeren-café-catering-website-refresh-2026-11-20.md`.

## Tasks

- [x] Confirm Zeren identity, café + catering scope, and verified Oval address
- [x] Add shared brand configuration, logo, favicon, and supplied brunch photo
- [ ] Rebrand navigation, home, menu, gallery, contact, and footer; remove legacy claims and contact details
- [ ] Preserve catering enquiries while withholding unconfirmed prices and tasting terms
- [x] Replace unrelated old menu items with confirmed café categories and visible dish names only; hide unconfirmed prices
- [ ] Verify desktop/mobile pages, navigation, basket, forms, and public copy
- [ ] Check remaining credits, complete verification, summarize outstanding items, and commit the finished work

## Interactive menu — 24 November 2026

- [x] Add full confirmed café categories and ingredient details to `/menu`
- [x] Add category navigation, dietary filters, allergen exclusions, and empty states
- [x] Add per-item price fields without publishing unapproved prices
- [x] Run filter tests and verify the interactive menu on desktop and mobile
- [x] Use full-width dish cards on phones and show confirmed-match counts on dietary filters
- [x] Test dietary matching, empty results, and the finished mobile layout (29 tests passed; phone preview checked)

## Vercel deployment preflight — 24 November 2026

- [x] Add SPA rewrites to `/index.html` for Vercel hosting
- [x] Run regression tests and check public route refreshes (23 tests passed; menu, gallery, contact, quote return 200 after refresh without runtime errors)
- [x] Confirm a successful preview build and record deployment limitations (preview build OK)
- [ ] Verify media delivery and sign-in redirects on the Vercel deployment (requires a Vercel deployment URL)

Deployment limitations: relative `/__l5e/assets-v1/` media depend on Lovable hosting and need a verified delivery solution on Vercel; the local catering preview shows a missing managed photo. Configure the existing public Vite environment variables in Vercel and authorize its sign-in callback origin before deployment acceptance. No Vercel deployment was performed.

## Blockers

- Named Zeren storefront and original video files are not attached.
- Zeren menu prices are intentionally not shown until the user confirms them; current quote settings belong to the previous brand.