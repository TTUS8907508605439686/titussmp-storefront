# TitusSMP Storefront

Cloudflare Worker storefront for the TitusSMP Fourthwall shop.

## Cloudflare setup
- Connect this repository to the existing Worker named `titussmp-supporters`.
- Keep the existing Worker secret named `FOURTHWALL_API_TOKEN`. Never commit the token to GitHub.
- Build command: leave blank.
- Deploy command: `npx wrangler deploy`.
- Root directory: `/`.

The Worker serves the storefront at `/`, a health check at `/health`, and uses the Fourthwall Storefront API server-side.
