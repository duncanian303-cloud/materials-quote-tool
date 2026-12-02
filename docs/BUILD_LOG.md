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
