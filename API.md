
## API groups

- Public marketplace: settings, categories, products, shops
- Auth: token login, user session, permissions
- Admin: platform product, vendor, user, and moderation operations
- Vendor: owned shop and product operations
- Try-on: upload source photo, create task, poll task
- Cart and order shell: retained where the legacy UI requires it

## Route sources

- Root route files live under Laravel `Route-Inventory/`
- Main Marvel REST Route-Inventory live under `packages/marvel/src/Rest/Route-Inventory.php`

## Rules

- Do not expose payment completion Route-Inventory for MVP
- Keep destructive/payment endpoints guarded even if legacy Route-Inventory remain
- Keep vendor endpoints ownership-scoped so the `vendor` app can replace
  admin-hosted vendor flows cleanly
- Add new Route-Inventory to this file when behavior changes
