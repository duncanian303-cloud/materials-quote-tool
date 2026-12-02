# Build Log

## 2026-12-02: Kickoff
- Chose the building materials calculator and quote tool from a list of web app ideas.
- Decided: single-file HTML/JS first (no framework), so it runs anywhere and is easy to host on GitHub Pages.
- Scaffolded repo, README, MVP scope, and v0.1 calculator (walling + roofing + WhatsApp quote).
- Known gap: ratios and prices are placeholders pending real-world calibration.

## 2026-12-02: Docker hosting
- Added Dockerfile (nginx:1.27-alpine serving static index.html), .dockerignore and docker-compose.yml (host port 8080).
- Decided: keep the app a static page, so the container is tiny and needs no runtime.
- Not yet tested on a real Docker host.

## 2026-12-02: 3D house plan templates
- Added five plan templates (bedsitter, 1, 2, 3 bedroom, 2-floor maisonette) with a rotatable 3D view drawn on a plain canvas, no libraries.
- Picking a template or changing width/depth fills wall length, openings area and roof area, so the quote follows the plan.
- Decided: no 3D library, so the Docker image stays a single static file and works offline.
- Known gaps: window and door openings are not drawn in 3D; internal layouts are simple sample plans.

## 2026-12-02: Components and compound settings
- Doors and windows are now a list: add, remove, choose wall, floor and position. They are drawn on the 3D model and drive the opening area in the quote.
- Added component switches: roof, inside walls, front porch.
- Added compound settings: block wall or chain-link fence, height, space on each side, gate (width and position), cabro paving. Block compound walls feed the block, cement and sand quantities; fence, gate and paving are separate quote lines.
- Quote rows with zero quantity are dimmed and left out of the WhatsApp message.
- Known gaps: no extension rooms or custom partitions yet; gate and paving prices are placeholders.

## 2026-12-02: Ready designs (simple mode)
- Added a "Pick a ready design" mode with 26 designs (bedsitters, 1 to 4 bedroom, maisonettes, rentals, hostel, shops), category filters, plan sketches and an estimated price per design.
- Each design sets size, floors, roof pitch, porch, compound and paving. "Customize this design" opens it in the detailed mode.
- Refactored quantity maths into shared functions so card estimates and the live quote use the same formulas.
- Known gaps: layouts are simple sample plans, not architect drawings; prices on cards use placeholder unit prices.
