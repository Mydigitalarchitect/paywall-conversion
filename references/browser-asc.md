# Browser — App Store Connect checklist

Use `cursor-ide-browser` (lock → navigate → snapshot → act → unlock).

Team context (Theramate): often team `X3GU2G68AL`. Prefer existing ASC API key
for bulk reads; use Browser when UI-only or API 403s.

## Per subscription product

Open:  
`https://appstoreconnect.apple.com/apps/{ASC_APP_ID}/distribution/subscriptions`

For each product (weekly / yearly):

- [ ] Reference name + Product ID match RC  
- [ ] Duration / group membership correct  
- [ ] Localization display name + description  
- [ ] Availability / pricing (equalize territories)  
- [ ] Introductory offer (free trial) if designed — prefer clear duration, no confusing toggle  
- [ ] Review screenshot (clears MISSING_METADATA)  
- [ ] Tax category sensible  

## Offer codes (optional Apple coupons)

Path: subscription → Offer Codes → Create  

- Mode: **Free** / free trial period for 100% off windows  
- Custom code (e.g. seasonal) vs one-time codes  
- May take up to ~1 hour to become redeemable  
- App: `Purchases.shared.presentCodeRedemptionSheet()` + `syncPurchases()`  

Note: Custom RC promotional codes (server grant) will **not** appear here.

## App-level submission blockers (monetized apps)

- [ ] Pricing and Availability set (free or paid schedule)  
- [ ] App Privacy published  
- [ ] Screenshots for required sizes  
- [ ] `contentRightsDeclaration`  
- [ ] Build attached; export compliance / encryption answered  

## Browser verification after RC publish

1. ASC subscriptions show Ready / Approved (or clear metadata)  
2. Sandbox: purchase from device → RC customer shows store transaction  
3. Optional: RC dashboard customer lookup matches entitlement  

## Do not

- Create misleading “free trial” UI that disagrees with ASC price  
- Rely on Browser alone when MCP can create offerings/paywalls faster  
- Commit ASC/.p8 secrets into the skill or repo  
