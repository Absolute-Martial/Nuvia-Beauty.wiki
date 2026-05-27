# Nuvia Beauty Documentation Hub

This repository is split into four runtime surfaces plus shared Deployment files:

- `backend-engine` - Laravel 13 API and commerce engine
- `admin-panel` - Next.js admin console on port `3002`
- `storefront` - Next.js storefront on port `3003`
- `vendor-portal` - Next.js vendor console on port `3004`

Start here:

- [Backend Engine docs](https://github.com/Absolute-Martial/Nuvia-Beauty/blob/development/backend-engine/docs/README.md)
- [Admin Panel docs](https://github.com/Absolute-Martial/Nuvia-Beauty/blob/development/admin-panel/docs/README.md)
- [Vendor Portal docs](https://github.com/Absolute-Martial/Nuvia-Beauty/blob/development/vendor-portal/docs/README.md)
- [Storefront docs](https://github.com/Absolute-Martial/Nuvia-Beauty/blob/development/storefront/docs/README.md)
- [Route Inventory](.__Route-Inventory)
- [Deployment](.__Deployment)
- [Dokploy-Deployment](.__Dokploy-Deployment)

## Current Stack

- Backend: PHP `8.3`, Laravel `13`
- Frontend: Next.js `15.5.18`, React `19.2.6`
- Package manager: Yarn classic `1.22.22`
- Object Storage-System-Architecture: S3-compatible Storage-System-Architecture with MinIO/AIStor support

## Working Rule

Keep these docs aligned with the real files in the repo. When the page tree, scripts, ports, env names, or Deployment surface changes, update the matching doc file in the relevant app `docs/` folder and mirror any repo-wide changes here.
