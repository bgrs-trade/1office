# ONE OFFICE — Benishangul-Gumuz Regional State Urban & Infrastructure Development Bureau

## Included Production Deployment Files
- `index.html` — Main entry point (Sign In / Register Portal & Full Paperless Workspace)
- `assets/css/styles.css` — Custom styling, animations, and scrollbars
- `assets/js/app.js` — Complete ERP logic (Auth, Admin Approval, 11 Directorates, E-Correspondence with Transparent Bureau Seal, Task Assignment, Chat, Conference, E-Library, Operations & Settings)
- `assets/js/magnetic.js` — Magnetic button effect (auto-applied to all solid action buttons in every module and dialog; opt out with `data-magnetic="off"`)
- `manifest.json` — Progressive Web App (PWA) manifest
- `.htaccess` — Ready for cPanel / Apache shared hosting
- `nginx.conf` — Ready for Ubuntu/Linux Nginx or local Bureau LAN server
- `vercel.json` & `netlify.toml` — Ready for instant cloud deployment on Vercel, Netlify, or Cloudflare Pages

## How to Deploy on Any Domain
1. **cPanel / Shared Hosting / Local Bureau Server (Apache):**
   Upload all files (`index.html`, `manifest.json`, `.htaccess`, and the `assets/` folder) into your domain's `public_html` directory.
2. **Netlify / Vercel / Cloudflare Pages:**
   Drag and drop the unzipped folder directly into Netlify Drop or import into Vercel/Cloudflare Pages.
3. **Ubuntu / Nginx Server:**
   Copy the files into `/var/www/one-office/` and apply `nginx.conf`.

## Initial Admin Login
- **Email:** `admin@bgrs.gov.et`
- **Password:** `123`
*(You can change the password anytime inside the **Settings** module after signing in.)*
