# Spaghetti Rec Community Website

A static Rec.net-inspired community portal for Spaghetti Rec. Deploy on Cloudflare Pages with no build step and output directory `/`.

The page calls `/api/v1` on its own origin by default. For a separate API host, edit the `API` constant near the top of the script in `index.html` to the API base URL (for example `https://YOUR-API.workers.dev/api/v1`) and allow the website origin in API CORS settings.

Account and room data require the API repository's D1 database binding and `schema.sql` setup. See the API repository README.
