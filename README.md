# paywall-conversion

Cursor Agent Skill for shipping subscription paywalls with:

- Conversion research priors (Mobbin × Jonathan Parra / ~3k paywalls)
- **RevenueCat MCP** (offerings, entitlements, paywalls)
- **App Store Connect Browser** workflows (pricing, trials, offer codes)

## Install

### Cursor / Claude-style skills folder

```bash
git clone https://github.com/Mydigitalarchitect/paywall-conversion.git
cp -R paywall-conversion ~/.agents/skills/paywall-conversion
# optional Cursor path:
cp -R paywall-conversion ~/.cursor/skills/paywall-conversion
```

Or add as a git submodule under your project:

```bash
git submodule add https://github.com/Mydigitalarchitect/paywall-conversion.git .agents/skills/paywall-conversion
```

### Invoke

```text
use paywall-conversion skill
```

```text
follow paywall-conversion for {app name}
```

## Layout

```
SKILL.md                 # agent entrypoint (required)
README.md
references/
  research-findings.md   # what actually converts / what not to copy
  revenuecat-mcp.md      # MCP tool map + happy path
  browser-asc.md         # ASC Browser checklist
  experiment-playbook.md # A/B variants + logging
```

## Requirements

- Cursor (or compatible agent) with skills enabled
- MCP server `user-revenuecat` for catalog/paywall APIs
- Browser access to App Store Connect for IAP metadata Apple doesn’t expose fully via API

## License

MIT
