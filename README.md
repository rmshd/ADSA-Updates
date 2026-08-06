# ADSA Updates – Full Fresh Project

ADSA – Alathurpadi Dars Students Association-നായി തയ്യാറാക്കിയ complete local digital signage project ആണ് ഇത്.

## Included

- Node.js + Express server on port `6060`
- New React admin design: Screens, Content, Sub-wings, Settings
- Separate Admin and Usthad login portals with server-enforced roles
- Real local JSON storage and real media uploads
- Draft slide editing and separate Save & Publish
- Portrait 1080 × 1920 TV player
- Full-video playback, active slide order, layouts and custom elements
- Blue-header / white-body Special Announcement
- Working Committee poster date/time support
- Top 10 wings without marks on TV
- Weekly meeting reminder from 6:00 AM to midnight
- Offline Cache API + Service Worker media cache
- Tailscale 8443 scripts
- Three Android source apps: TV Player, Admin App and Usthad App
- Backup, restore, diagnostics and troubleshooting documentation

## First Run

1. Open `scripts/01-install-and-build.bat`.
2. Then open `scripts/02-start-server-now.bat`.
3. Open `http://localhost:6060/admin`.
4. TV page: `http://localhost:6060/tv`.

Default first-run accounts:

- Student Admin: `admin` / `admin123`
- Usthad: `usthad` / `usthad123`

Change both passwords from Settings immediately. These are initial local defaults only.

## Public URLs

After Tailscale Funnel is configured:

- Admin: `https://desktop-skk238l.taildcd2ab.ts.net:8443/admin`
- Usthad: `https://desktop-skk238l.taildcd2ab.ts.net:8443/usthad`
- TV: `https://desktop-skk238l.taildcd2ab.ts.net:8443/tv`

## Important

- `node_modules` is intentionally not included. Run `npm install` once.
- No private `.env`, password, token, service key or keystore is included.
- The Android projects are source projects. Build signed APKs in Android Studio using your own private keystore.
- Since old project files were not supplied for this build, this ZIP contains a clean new data store rather than migrated old uploads/data.
