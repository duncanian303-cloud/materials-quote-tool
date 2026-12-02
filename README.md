# Materials Quote Tool

A free, no-install web calculator that turns wall and roof dimensions into a materials list and a priced quote, shareable over WhatsApp. Built for Kenyan builders, fundis and hardware shops.

**Status:** v0.1 (walling + roofing). See [docs/BUILD_LOG.md](docs/BUILD_LOG.md) for progress.

## Problem
Customers walk into a hardware store without knowing how much cement, blocks or iron sheets a job needs. Shop staff do the sums by hand, and quotes get lost in chats.

## What v0.1 does
- Walling: length, height, openings -> blocks, cement bags, sand
- Roofing: plan area, pitch factor -> iron sheets
- Editable unit prices -> line totals and grand total
- One-tap WhatsApp quote message

## Two modes
- **Pick a ready design:** 26 ready-made house, rental, hostel and shop designs with a plan sketch and an estimated price. Choose one and get the quote.
- **Customize details:** change size, doors and windows, roof, porch, compound wall or fence, gate and paving.

## Run it
Open `index.html` in a browser. No build step, no dependencies.

## Run with Docker
```
docker compose up -d --build
```
Then open http://localhost:8080. Stop it with `docker compose down`.

Without Compose:
```
docker build -t materials-quote-tool .
docker run -d --name materials-quote-tool -p 8080:80 --restart unless-stopped materials-quote-tool
```
The image is `nginx:1.27-alpine` serving the static `index.html`. To deploy on a VPS, install Docker, clone this repo, and run the compose command above. Put a reverse proxy (Caddy or nginx) with HTTPS in front when you attach a domain.

## Docs
- [docs/MVP_SCOPE.md](docs/MVP_SCOPE.md): what is in and out, and the roadmap
- [docs/BUILD_LOG.md](docs/BUILD_LOG.md): dated log of decisions and changes

## Important
Material ratios and prices in the app are **starting rules of thumb, not verified figures**. Calibrate them against real site and shop data before sending quotes to customers (see MVP_SCOPE.md).
