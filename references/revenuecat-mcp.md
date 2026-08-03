# RevenueCat MCP workflow

MCP server id: `user-revenuecat`

Before any call: discover schema with `GetMcpTools` for that server/tool.

## Tool map (paywall shipping)

| Goal | Tools |
|------|--------|
| Orient | `list-projects`, `list-apps`, `list-app-public-api-keys` |
| Catalog | `list-products`, `create-product`, `create-product-prices`, `get-product` |
| Access | `list-entitlements`, `create-entitlement`, `attach-products-to-entitlement`, `get-products-from-entitlement` |
| Storefront | `list-offerings`, `create-offering`, `update-offering`, `create-packages`, `attach-products-to-package`, `list-packages`, `get-offering`, `get-offering-prices` |
| Paywall UI | `list-paywalls`, `get-paywall`, `create-paywall-ai`, `edit-paywall-ai`, `get-paywall-ai-task`, `publish-paywall`, `unpublish-paywall`, `render-paywall-screenshot` |
| Comp / QA | `grant-customer-entitlement` (promotional; needs customer id + `expires_at`) |
| Store state | `get-product-store-state`, `set-product-store-state`, `submit-products-to-store`, `upload-product-store-state-screenshot` |
| Experiments | `list-experiments`, `list-targeting-rules`, `list-audiences` |

## Happy path (new app)

```
create-project (if needed)
  → create-app (iOS bundle id)
  → create-product (weekly + yearly) + prices
  → create-entitlement (e.g. premium)
  → attach-products-to-entitlement
  → create-offering (current)
  → create-packages ($rc_weekly, $rc_annual) + attach products
  → create-paywall-ai (multi-page / risk-reducing copy)
  → get-paywall-ai-task until done
  → publish-paywall
  → list-app-public-api-keys → put public key in app only
```

## Paywall AI prompts (align with research)

When calling `create-paywall-ai` / `edit-paywall-ai`, bias the brief toward:

- Multi-step: outcome → social proof → pricing  
- Yearly highlighted; weekly secondary  
- Subtitle: “No commitment. Cancel anytime.”  
- Trial timeline if intro offer exists  
- CTA with outcome language + chevron if builder supports  
- Avoid spin wheels / fake countdown  

After publish, confirm with `get-paywall` + `list-offerings` (current offering).

## Promotional “100% off” compatible with RC

| Method | Use |
|--------|-----|
| `grant-customer-entitlement` | Known users / review / press — needs app user id |
| Server redeem API → RC v1 promotional grant | Custom codes like `PIXELISLAND` (secret key server-side) |
| ASC Offer Codes + `presentCodeRedemptionSheet` | Apple-redeemable codes; RC syncs after redeem |

Never: client-only unlock without RC.

## Secret keys

- Public SDK key → app  
- Secret API key → Vercel/backend / CI only; create in RC dashboard if missing  
