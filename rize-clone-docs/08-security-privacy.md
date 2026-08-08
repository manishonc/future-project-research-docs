# 08 — Security, Privacy & Compliance

Privacy is the product promise in this category (Rize leads with "no screenshots, no keyloggers"). We match their stance and go further with local mode.

---

## 1. Privacy Model (product-level)

**We capture only:** app name, window title, URL, timestamps, calendar event metadata.
**We never capture:** screenshots, screen recordings, keystrokes, mouse movement, webcam, message/email bodies, clipboard.

User controls (Rize parity + extras):
- Pause tracking / Do-Not-Track apps & sites (excluded at capture, never leaves device)
- Incognito windows never tracked (extension flags them)
- Review-before-share: team admins see only approved, team-tagged entries; raw events are architecturally single-user (RLS, no admin path)
- Full export (JSON/CSV) + one-click account deletion (hard delete within 30 days)
- **Local-only mode (differentiator):** events stay in device SQLite; cloud sync off; AI via local Ollama or disabled

## 2. Data Security

| Area | Control |
|---|---|
| Transport | TLS 1.2+ everywhere; HSTS; cert pinning in desktop/mobile apps |
| At rest | AES-256 (RDS/S3 encryption); integration tokens + webhook secrets envelope-encrypted via KMS |
| Secrets | AWS Secrets Manager; no secrets in code/CI logs |
| Auth | Argon2id password hashing (if passwords); magic links single-use 15-min; OAuth state+PKCE; session rotation; API keys hashed, prefix-identifiable, revocable |
| Titles/URLs | Treated as sensitive: excluded from logs/APM traces/error reports (scrub in Sentry beforeSend) |
| Access | SSO + hardware MFA for staff; least-privilege IAM; prod access audited; no standing DB access |
| Backups | ≥2×/day + WAL PITR (Rize's stated posture); restore drills quarterly |
| AppSec | Dependency scanning, secret scanning, SAST in CI; annual external pentest; responsible-disclosure page |

## 3. Compliance Roadmap

| When | What |
|---|---|
| Launch | GDPR + CCPA compliant (DPA available, SCCs, data map, DSR tooling: export/delete self-serve) |
| Launch | Privacy policy in plain English + "what we can/cannot see" page (trust content — Rize's converts) |
| +6 mo | SOC 2 Type I (Vanta/Drata-assisted) — Rize still only has it "on roadmap"; beating them here wins team deals |
| +12–18 mo | SOC 2 Type II; pen-test report available under NDA |
| Enterprise | SSO/SAML + SCIM (WorkOS), retention policies per org, EU data residency option (aws eu-central-1 cell), on-prem/self-hosted tier (our local-first architecture makes this cheaper than it was for Rize) |

## 4. AI-Specific Privacy

- LLM calls: no-training flags / zero-retention endpoints; DPAs with OpenAI/Anthropic/Google
- PII regex scrub on titles before prompting; URL query strings never sent
- Per-user AI toggle; BYO keys (their vendor relationship, not ours); local model option
- Enterprise: NIST AI RMF alignment statement (Rize claims this)

## 5. Employee-Monitoring Ethics & Legal

Positioning is anti-surveillance, but time data is still workplace data:
- Employee consent flow at team join (explicit, logged); jurisdictional notices (EU works councils, EU/CA two-party-consent-adjacent norms)
- Admin can never enable screenshots/keylogging — capability doesn't exist (marketing point)
- Data ownership: individual owns raw activity; workspace owns approved entries tagged to it (mirror Rize's model; spell out in ToS)
- Retention defaults conservative; "right to disconnect" friendly (quiet hours = no tracking by default outside work hours if user sets them)

## 6. Threat Model Highlights

1. **Stolen device token** → scoped to ingest-only, per-device revocation, anomaly detection on volume/geo.
2. **Title/URL leakage via logs** → scrubbing + structured-log allowlist; tested in CI.
3. **Malicious workspace admin** → RLS + no-raw-access invariant; approval flow; audit log of admin queries.
4. **Extension MITM** → native messaging only to signed desktop binary; extension→API direct path uses per-user token.
5. **LLM prompt injection via window titles** → treat titles as untrusted input in prompts; JSON-schema-constrained outputs; no tool-calling from categorization prompts.
6. **Supply chain** → lockfiles, provenance checks, signed releases, notarization/signing pipelines isolated.
