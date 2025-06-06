
---

### 📄 `PBX-Layer-Troubleshooting.md`

```markdown
# PBX Logic Layer Troubleshooting

## Symptoms
- Cannot dial internal or external
- Inbound calls don’t route
- Trunk issues

## Checklist
- Inbound Routes: Check DID and CID match
- Outbound Routes: Verify dial patterns and trunk order
- Trunks: Check registration status
- Use CLI for live call trace:
    Sngrep
