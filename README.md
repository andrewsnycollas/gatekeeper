# Gatekeeper PWA - Quick Start

Drop these files into your `gatekeeper` GitHub repo root and enable GitHub Pages (branch `main` or `gh-pages`). 
GitHub Pages will serve over HTTPS so camera access and PWA install will work.

## Files included
- index.html  (main app)
- manifest.json
- service-worker.js
- README.md

## How to test locally
1. Serve via a local web server (Python 3): `python -m http.server 8000`
2. Open `http://<your-pc-ip>:8000` on your phone browser (same Wi‑Fi network).
3. Add to Home Screen in Chrome and test camera/scan functionality.

## Basic guard workflow
1. Open app, scan QR on windshield.
2. Press **Red** when leaving, **Green** when returning.
3. Open **Outside Now** to see who is currently out.
4. To sync with another phone: Sender -> Share, Receiver -> Import -> scan frames.
5. Guards can access **Test Sync** by holding Red for 10s or via admin menu for training.

## Admin
- Enter admin via sequence: Green, Green, Red, Green then hold Green for 10s.
- Admin can generate new vehicle QR, export logs (.xlsx), or clear data.
