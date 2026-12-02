# MVP Scope

## Users
1. Customers estimating a small build before buying
2. Hardware shop staff producing a fast quote at the counter

## In v0.1
- Walling and roofing calculators (single page, client-side only)
- Editable assumptions (wastage, blocks per m2, blocks per bag, blocks per tonne of sand, sheet cover)
- Editable unit prices
- WhatsApp share link

## Out for now
Foundations and slab, steel/rebar, plumbing, accounts, saved quotes, PDF export, live price feeds.

## Roadmap
- v0.2: foundation + slab (cement, ballast, sand, steel)
- v0.3: price list loaded from Google Sheets / CSV
- v0.4: printable PDF quote with shop branding
- v0.5: save quotes, quote history

## Validation to do (before real customers)
- [ ] Verify blocks per m2 for the block sizes actually sold
- [ ] Measure real cement bags and sand per 100 blocks on a job
- [ ] Confirm iron sheet effective cover width per gauge/profile
- [ ] Replace sample prices with the shop's current prices
- [ ] Test with 3 real past jobs and compare to what was actually used

## Hosting
- [x] Dockerfile and compose file added
- [ ] Test the container build and run locally
- [ ] Deploy to a VPS or small cloud host
- [ ] Add a domain and HTTPS via a reverse proxy
- [ ] Optional: GitHub Actions workflow to build and push the image on each commit
