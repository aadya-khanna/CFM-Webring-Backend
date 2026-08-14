# CFM Webring — Backend

Backend API powering the CFM webring, connecting member sites together with next/prev navigation and an embeddable widget.

## Tech stack
- TypeScript
- Node.js
- Express

## Endpoints
- `GET /api/members` — list of ring members by year
- `GET /api/navigate` — get the next/previous member site given a current URL
- `GET /api/widget` — returns an embeddable HTML/JS navigation widget for member sites
