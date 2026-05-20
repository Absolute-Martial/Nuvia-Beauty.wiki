
## Auth rules

- Use Sanctum tokens for API access
- Enforce admin, vendor, and customer permissions server-side
- Keep vendor access scoped to owned shops and products

## Private data rules

- User photos are private
- YouCam credentials are private
- Storage-System-Architecture credentials are private
- Settings JSON is private and not editable through public UI

## Route protection

- Admin Route-Inventory require admin permission
- Vendor Route-Inventory require vendor permission and ownership checks
- Try-on Route-Inventory require auth and rate limits
- Payment, withdrawal, payout, and settlement Route-Inventory stay disabled or guarded
- Vendor APIs must remain safe to expose only through the separate vendor app
