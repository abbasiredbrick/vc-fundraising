# Keystone Hub — Fundraising Context Brief

> Source: public product pages at https://keystonehub.si and its app subdomains, captured 2026-12-20.
> Everything in "Verified facts" is taken from those pages. Nothing in "To fill in" is invented —
> replace the placeholders with real numbers before running `/pitch-review`, `/qa-prep` or `/fundraise-plan`.
> Keystone Hub is a **Red Brick Smart Systems** product.

## One-liner

Keystone Hub is a UAE-built real estate software ecosystem: four live apps — **Keystone CRM**,
**Broker Briefcase**, **TrueRentor PMS** and **Sellbird** — that each work standalone but share
one platform (inventory, documents, client history, access control) when combined.

## Verified facts

### Company / positioning
- Built in the UAE for the UAE, Saudi Arabia and Pakistan.
- Sells "the whole property cycle, as apps that work alone or together."
- Anti-suite positioning: customers do not have to buy the whole suite to get the part they need.
  Each app is a complete product for the team that only needs that part.
- When a second app is added, there is no new login or migration: inventory, documents and client
  history are already the same records.
- 4 apps live today; 1 more app is "in the works" (undisclosed — described as connecting the people
  in the ecosystem to the people looking for them).
- Shared platform capabilities across apps: leads/inbox, inventory, documents, AI (OpenAI, Claude,
  Gemini, Ollama or any OpenAI-compatible model), roles & permissions with authorised document
  links, web + iOS + Android, own-domain deployment.
- Security/compliance: TOTP 2FA (enforceable per workspace), SSO (Google, Microsoft, Okta), eleven
  roles + granular permissions, audit log export, GDPR & Do Not Contact, private documents behind
  time-limited authorised links, seven languages.
- AI runs on the customer's own plan/providers where relevant (no forced per-token bill).

### Products

| Product | URL | Who it is for | Core job | Key proof points / wedge |
|---|---|---|---|---|
| **Keystone CRM** | https://crm.keystonehub.si/ | Real estate brokerages and property developers (also Services, Trading, Hybrid modes) | Portal leads, WhatsApp inbox, inventory, offers and e-signature in one workspace | Property Finder / Bayut / Dubizzle leads by webhook (with 3-hour overlapping polling window); forward-only outcome automation (a recorded outcome moves lead, stage and deal together); Lost requires engagement + proof; Won blocked until signed offer is on file and commission split snapshotted; buildings/communities/landlords as records; WhatsApp Cloud API inbox; itemised offer letters signed from a phone link; per-workspace portal/mailbox/number credentials; multi-workspace installs |
| **Broker Briefcase** | https://briefcase.keystonehub.si/ | Individual brokers / agents | The broker's own portable book — inventory, leads, clients, landlords, investors — carried from one brokerage to the next | Broker owns the relationship and history; plugs into a brokerage's Keystone CRM instead of replacing it; company keeps its pipeline, broker keeps the book; requires the brokerage to run Keystone CRM (the two are normally taken together) |
| **TrueRentor PMS** | https://pms.keystonehub.si/ | Sublease operators, managing agents, owner-operators | Buildings, units, subleases, owners, permits, handovers, cheques and remittances — one record per unit | Units stay draft until legally rentable (master lease / management contract / ownership); Tawtheeq & DARI gate the move-in permit; renter-signed handovers with photos frozen as a snapshot; single ledger for rent in, payouts, deposits, post-dated cheques and remittances; owner statement derived from rent actually collected; broker licence/ID verification and first-registration rule; live availability API + broker portal; renter and owner portals |
| **Sellbird** | https://sellbird.keystonehub.si/ | Keystone Hub tenants / property businesses doing outbound | Autonomous outreach engine: finds ICP companies, verifies decision-maker email, writes personal cold email + social post, handles replies | Approval-first Outbox with pre-send safety gate; verified addresses only; free OpenStreetMap discovery or paid source; reads company sites for buying signals; works the existing Keystone `/coldcalls` master list; runs on customer's own OpenRouter / Claude / Codex / OpenAI-compatible plan; included for Keystone Hub tenants |

### Product-specific "earned secret" / moat candidates (hypotheses to validate with the founder)
- **CRM:** Most real estate CRMs *record* what happened; Keystone *enforces what is allowed to happen*
  (outcome-driven, forward-only pipeline; evidence required to mark Lost or Won).
- **TrueRentor PMS:** Others *store* the tenancy; TrueRentor *enforces the legal sequence* (rentable
  before listed, registration before permit, signature before handover, collections before remittance).
- **Broker Briefcase:** The industry assumes the employer owns the broker's book; Briefcase flips
  ownership to the broker while still feeding the brokerage's CRM — an unusual two-sided wedge.
- **Ecosystem:** Every competitor sells a suite that forces modules on the buyer; Keystone sells
  complete standalone apps that become one platform only when the customer adds the next one.
- **Sellbird:** Outbound tooling either sends lists or writes posts; Sellbird researches, writes
  both, and gates every send on approval — on the customer's own AI plan.

### "Why now" candidates (verify which is real and anchor to a date/event)
- UAE / KSA / Pakistan property market digitisation and portal adoption (Property Finder, Bayut,
  Dubizzle) makes portal-lead response time and compliance the bottleneck.
- AI cost collapse (open models / customer-owned plans / local Ollama) makes an embedded AI layer
  viable without per-token billing.
- Regulatory enforcement in the UAE (Tawtheeq / DARI, broker licensing, Emirates ID binding)
  raises the cost of manual workarounds.
- Broker mobility / talent churn makes portable books (Briefcase) a live pain point.

## To fill in (critical — the agents will probe these)

| Field | Value |
|---|---|
| Fundraising stage / round | _TBD_ |
| Target raise amount | _TBD_ |
| Current MRR / ARR and MoM growth | _TBD_ |
| Paying customers / workspaces per app | _TBD_ |
| Breakdown: CRM vs Briefcase vs TrueRentor vs Sellbird | _TBD_ |
| Churn / net revenue retention | _TBD_ |
| ACV / pricing per product and bundle | _TBD_ |
| Sales cycle length, CAC, payback | _TBD_ |
| Gross margin / hosting & AI cost | _TBD_ |
| Burn rate and runway (months) | _TBD_ |
| Team size, founders, key hires | _TBD_ |
| Existing investors / committed capital | _TBD_ |
| Strongest customer story with numbers | _TBD_ |
| Biggest weakness / risk | _TBD_ |
| Target investor list or geography | _TBD_ |
| The future 5th app (if disclosable in pitch) | _Undisclosed_ |
