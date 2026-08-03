# Experiment playbook

## Cadence

1. Ship a **simple base wall** (2 plans, clear trial, cancel-anytime).  
2. Measure baseline: trial start, trial→paid, D7 retention, LTV proxy.  
3. Run **one radical design** at a time (not ten copy tweaks).  
4. Keep winner; archive loser notes in app `docs/REVENUECAT_SETUP.md`.

## Radical variants to rotate

| Variant | Idea |
|---------|------|
| A Timeline | Blinkist-style trial schedule before CTA |
| B Pay ramp | Single “Redeem free week” — minimal chrome |
| C Table | Feature comparison “Free vs Premium” |
| D Video / demo | Product in action above prices |
| E Long-form | Dense educational wall (may beat pretty) |
| F Multi-page | Outcome → proof → price (default research bet) |
| G Exit sheet | Yearly decline → monthly offer |

## Placement tests (lifecycle)

| Placement | Question |
|-----------|----------|
| End of onboarding | Natural segue after “plan ready”? |
| Feature gate | Soft-close still allows core free loop? |
| Settings / Unlock | Restore + redeem discoverable? |
| Win-back | Shown when leaving premium path? |

## Guardrails

- If weekly LTV strategy uses aggressive patterns, label experiment **short-term**
  and schedule a trust-safe follow-up.  
- Any discount claim must match ASC / RC configuration.  
- Prefer longer trial over fake scarcity for brand apps (Pixel Buddy, Tend, etc.).

## Logging template

```markdown
### YYYY-MM-DD — {App} paywall
- Placement:
- Variant:
- RC offering / paywall id:
- Hypothesis:
- Primary metric:
- Result:
- Decision: ship | iterate | revert
```
