# Test & Verification Ledger — Mailchimp Connector

**App ID:** `mailchimp-connector`  
**Last Updated:** 2026-09-16  
**Registration Target:** https://login.mailchimp.com/signup/  
**Auth Mechanism:** API Key + Data Center prefix  
**Core Domain Scope:** Email: audiences, members, campaigns  

---

## 1. Test History & Stage Breakdown

| Date | Verification Stage | Method | Result | Evidence / Details |
|---|---|---|---|---|
| 2026-08-31 | Platform Contract Audit | Static Parser | ✅ Passed | Fixed ActionResult/Entity signatures, secrets declared |
| 2026-09-15 | PST D-Layer Verification | D1-D4 Standard | ✅ Passed | Zero secret leak, strict typing, schema alignment |
| Pending | Live Screen/GUI Registration | OS Mouse/Keyboard (cliclick/Chrome) | ⏳ Ready | Awaiting account signup & API token issuance |
| Pending | Live Provider CRUD E2E | Vendor API + ctx.store | ⏳ Ready | Awaiting Live Token |

---

## 2. Capability Matrix & Tools Audited (13 tools)

- `connect_mailchimp`: contract validated (PST ready)
- `list_connections`: contract validated (PST ready)
- `disconnect_mailchimp`: contract validated (PST ready)
- `list_audiences`: contract validated (PST ready)
- `create_audience`: contract validated (PST ready)
- `list_members`: contract validated (PST ready)
- `upsert_member`: contract validated (PST ready)
- `list_tags`: contract validated (PST ready)
- `create_tag`: contract validated (PST ready)
- `list_campaigns`: contract validated (PST ready)
- `create_campaign`: contract validated (PST ready)
- `send_campaign`: contract validated (PST ready)
- `audit_mailchimp_account`: contract validated (PST ready)

---

## 3. Screen / Browser Test Execution Protocol (For Next Session)
1. Launch Chrome directly to `https://login.mailchimp.com/signup/`.
2. Complete signup / OAuth via `vlad@bluebeeweb.com`.
3. Extract `API Key + Data Center prefix` via GUI navigation.
4. Call `connect_mailchimp_connector` in Imperal OS panel.
5. Run live create/read/delete verification cycle with Zero Residue.
