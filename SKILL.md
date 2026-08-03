---
name: paywall-conversion
description: >-
  Design, ship, and iterate subscription paywalls using conversion research,
  RevenueCat MCP, and App Store Connect Browser workflows. Use when the user
  mentions paywalls, monetization, offerings, entitlements, trials, pricing
  experiments, exit-intent offers, redeem codes, RevenueCat paywalls, Superwall,
  Mobbin paywall patterns, or asks to improve conversion / LTV / retention for
  IAP subscriptions.
---

# Paywall Conversion

Turn paywall work into a **lifecycle monetization system**, not a single screen.
Ground designs in researched patterns, implement via **RevenueCat MCP**, verify
and configure Apple-side pieces in **Browser (App Store Connect)**.

## Sources (cite when deciding)

- Mobbin: *We Studied 2,995 Paywalls. Here’s What Actually Converts.* (Jul 2026)
- Jonathan Parra (“The Paywall Guy”) / Tapas Growth — 4,700+ paywalls
- Team apps already on RevenueCat: Pixel Buddy, Tone Finder, InnerPlay (and others)

Detailed findings: [references/research-findings.md](references/research-findings.md)

## Non-negotiables

1. **Paywall is a flow**, not a screen. Decision often happens *before* the wall
   (onboarding outcome, feature gate, win-back). Design the path that leads there.
2. **Optimize for retention + LTV**, not only trial starts. Short-term dark patterns
   that burn trust are out of scope unless the user explicitly wants a throwaway test.
3. **Apple-compliant.** No fake urgency theater as default. No free-trial toggles
   that confuse price. Prefer longer trials / clear timelines over “spin the wheel.”
4. **RevenueCat is source of truth** for entitlements. Never unlock Premium with a
   local-only flag that breaks Restore.
5. **Default packaging:** yearly as primary (highest LTV); at most **two** visible
   plans on the base wall; hide more behind “View all plans.”

## When invoked — workflow

Copy and track:

```
Paywall task:
- [ ] 1. Context (app, gate moment, current offering/entitlement IDs)
- [ ] 2. Hypothesis (what converts + why; metric: trials / paid / LTV)
- [ ] 3. RevenueCat MCP (products → entitlement → offering → packages → paywall)
- [ ] 4. Browser ASC (prices, intro offers, screenshots, offer codes if needed)
- [ ] 5. Client wiring (gate + PaywallView / RC UI + restore + optional redeem)
- [ ] 6. Verify (sandbox purchase, restore, entitlement active)
- [ ] 7. Experiment notes (what to A/B next)
```

### 1) Context

Identify from the repo (do not invent IDs):

| Need | Where |
|------|--------|
| Bundle ID / ASC app | `docs/REVENUECAT_SETUP.md` or app config |
| RC project / entitlement / offering | same docs + MCP `list-*` |
| Gate moment | onboarding end / feature unlock / settings / exit |
| Current paywall | RC `list-paywalls` / `get-paywall` |

### 2) Hypothesis (research-backed defaults)

Prefer these **first** experiments (see research file for why):

| Lever | Default bet |
|-------|-------------|
| Structure | Multi-page / progressive sell → then pricing |
| Risk reduction | “No commitment · Cancel anytime”; trial timeline |
| CTA | Outcome-named CTA + trailing chevron (testable) |
| Exit | Soft exit sheet → monthly if yearly declined (not aggressive last-second “80% off” unless seasonal) |
| Framing | Outcome/future-state copy; weekly price breakdown; social proof |
| Avoid | Spin-the-wheel, fake countdown, dropshipping urgency as brand default |

Ugly dense walls sometimes win. If data conflicts with aesthetics, **ship the winner**.

### 3) RevenueCat MCP (required)

Server: `user-revenuecat`. Always `GetMcpTools` for the tool schema before calling.

Canonical order:

1. `list-projects` → pick project  
2. `list-apps` / `list-app-public-api-keys`  
3. `list-products` / `create-product` (+ `create-product-prices` if needed)  
4. `list-entitlements` / `create-entitlement` → `attach-products-to-entitlement`  
5. `list-offerings` / `create-offering` → `create-packages` → `attach-products-to-package`  
6. `create-paywall-ai` or `edit-paywall-ai` → poll `get-paywall-ai-task`  
7. `publish-paywall` on the target offering  
8. Optional: `render-paywall-screenshot`, `grant-customer-entitlement` (comps / QA)  
9. Optional promo path: server-side grant or ASC offer codes (not a local unlock)

Details: [references/revenuecat-mcp.md](references/revenuecat-mcp.md)

### 4) Browser — App Store Connect

Use `cursor-ide-browser` for anything RC cannot finish (IAP metadata, intro offers,
offer codes, pricing equalization, review screenshots).

Checklist: [references/browser-asc.md](references/browser-asc.md)

### 5) Client wiring (Expo / native)

- Gate on entitlement id (e.g. `premium`) from `CustomerInfo`  
- Show RC remote paywall (`PaywallView` / RevenueCatUI) on the **chosen moment**  
- Restore Purchases must refresh entitlement  
- Optional: Redeem Code → server grants RC promotional entitlement **or**
  `presentCodeRedemptionSheet()` for Apple Offer Codes  
- Do **not** soft-paywall “create” flows if the product promise is free to try
  (Pixel Buddy pattern: free create, pay to Send)

### 6) Verify

- Sandbox purchase → entitlement active  
- Kill app → still premium  
- Restore on second device/account story  
- Close paywall without purchase → app still usable per product rules  

### 7) Experiment notes

Record in the app’s `docs/REVENUECAT_SETUP.md` (or create it):

```markdown
## Paywall experiment log
| Date | Change | Metric | Result | Keep? |
|------|--------|--------|--------|-------|
```

## Output format

When finishing a paywall task, report:

1. **Gate moment** + packaging (plans shown)  
2. **RC IDs** (project, entitlement, offering, paywall)  
3. **ASC actions** done in Browser  
4. **Client files** touched  
5. **Next A/B** (one radical design test > ten microtweaks)

## Anti-patterns

- Single hard paywall as the only monetization touch  
- Three+ plans on the first pricing screen  
- Local `UserDefaults` “isPremium” without RC  
- Fake scarcity / predetermined spin wheels as long-term brand  
- Copying ClassPass-style cancel friction into our products  

## Related

- [references/research-findings.md](references/research-findings.md)  
- [references/revenuecat-mcp.md](references/revenuecat-mcp.md)  
- [references/browser-asc.md](references/browser-asc.md)  
- [references/experiment-playbook.md](references/experiment-playbook.md)  
