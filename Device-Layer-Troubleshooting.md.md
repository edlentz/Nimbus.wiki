
---

### 📄 `Device-Layer-Troubleshooting.md`

```markdown
# Device Layer Troubleshooting

## Symptoms
- Phone won't register
- Drops calls or reboots
- No audio or wrong behavior

## Checklist
- Firmware up to date
- SIP server, port, user/pass correct
- Match codecs (G711, G729, etc.)
- Set correct time zone and NTP
- Use STUN if behind NAT
- Reboot or reset and re-provision
- Banned in Intrusion Detection?

## Devices Overview

| Device Type | Key Configs |
|-------------|-------------|
| IP Phones   | SIP server, port, NAT, codec |
| Softphones  | SIP URI, push config, NAT     |
| ATAs        | FXS port, gain, codecs         |
| Gateways    | Signaling type, trunk binding  |