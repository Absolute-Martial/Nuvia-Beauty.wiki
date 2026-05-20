
## Public Route-Inventory

- `/`
- `/products/[slug]`
- `/shops/[slug]`
- `/categories/[slug]`
- `/cart`
- `/checkout`
- `/try-on`

## Notes

- The storefront is public.
- The Nuvia-Beauty-Wikipage lives at `/`.
- Try-on flows should call the backend through the shop-origin proxy.
- Private admin or vendor Route-Inventory must never be surfaced here.
