# Keystone Hub — VC Fundraising Plugin Playbook

How to use the `vc-fundraising` Claude Code plugin for **Keystone Hub**
(https://keystonehub.si) and its live products: **Keystone CRM**, **Broker Briefcase**,
**TrueRentor PMS** and **Sellbird**.

The plugin is installed from the local clone at `/Users/abbasi/vc-fundraising`.
The company facts live in [`COMPANY_CONTEXT.md`](./COMPANY_CONTEXT.md) — update the
"To fill in" table before running the commands so the scores are based on real numbers.

---

## 0. One-time activation

```bash
claude            # start Claude Code in /Users/abbasi/vc-fundraising
/login            # or `claude auth login` — plugin commands need an authenticated session
```

Verify the plugin is loaded inside Claude Code:

```
/plugin
```

You should see `vc-fundraising` enabled from `vc-fundraising-marketplace`.

> Command names are namespaced in Claude Code: `/vc-fundraising:pitch-review`,
> `/vc-fundraising:build-narrative`, etc. Typing `/` and choosing the `vc-fundraising`
> group works too.

---

## 1. Recommended sequence for Keystone Hub

| Order | Command | Goal | Output |
|---|---|---|---|
| 1 | `/vc-fundraising:build-narrative` | Turn the ecosystem story into a Sequoia-format narrative | Narrative arc, 10 slides, 30-second retell, flywheel |
| 2 | `/vc-fundraising:pitch-review` | Score the narrative/deck across 11 dimensions (out of 55) | Scorecard, top 3 fixes, rewritten weak sections |
| 3 | `/vc-fundraising:qa-prep` | Prepare for tough VC questions (ecosystem + per-product) | 10 hardest questions, ABM answers, live simulation |
| 4 | `/vc-fundraising:fundraise-plan` | Build the end-to-end raise plan | 13 proof points, target list tiers, week-by-week timeline |
| 5 | `/vc-fundraising:investor-update` | Monthly updates across the portfolio of apps | 5-15 update email with metrics and specific asks |
| 6 | `/vc-fundraising:board-deck` | Board meetings after the round | Sequoia 3-hour board deck + SCQA deep dives + pre-read |

Run the narrative **at the ecosystem level first** (one raise for Keystone Hub), then run
`pitch-review` on each product angle when you need product-specific GTM or spin-out narratives.

---

## 2. Copy-paste prompts

Replace any `[...]` with real numbers from your data room.

### A. Ecosystem narrative (main raise)

```
/vc-fundraising:build-narrative

Read keystone-hub/COMPANY_CONTEXT.md.

Company: Keystone Hub (https://keystonehub.si) — a UAE-built real estate software
ecosystem by Red Brick Smart Systems. Four live apps — Keystone CRM, Broker Briefcase,
TrueRentor PMS and Sellbird — each sold standalone, but sharing one platform
(inventory, documents, client history, access control) when combined. Initially
targeting UAE, Saudi Arabia and Pakistan.

Stage: [Seed / Series A], raising [$X]M.
Traction: [MRR/ARR, MoM growth, paying workspaces per app, churn, ACV, runway].
Team: [founders and key hires].

Key angle to test: the "standalone apps that compound into one platform" model vs.
the suite vendors (Property Finder CRM, Bayut/Gate, AppFolio/Buildium equivalents in
the region). Tell me if this is a real wedge or a positioning trap, and build the
10-slide narrative around the strongest truthful version of the earned secret.
```

### B. Score the current pitch / narrative

```
/vc-fundraising:pitch-review

Read keystone-hub/COMPANY_CONTEXT.md and [path to your deck or narrative file].

Score Keystone Hub across all 11 dimensions. Pay special attention to:
1. Is "apps that work alone or together" a defensible earned secret or a feature?
2. Does the story collapse four products into one 30-second retell a VC partner can
   repeat to their partnership?
3. Market size credibility for UAE/KSA/Pakistan real estate software — build it
   bottom-up from brokerages, sublease operators and managing agents, not top-down TAM.
4. Whether Keystone CRM and TrueRentor PMS should be pitched as one platform or two
   wedges with a shared data layer.
```

### C. Per-product deep dives (run one at a time)

**Keystone CRM** — brokerage/developer wedge:

```
/vc-fundraising:pitch-review

Read keystone-hub/COMPANY_CONTEXT.md, focusing on Keystone CRM
(https://crm.keystonehub.si): portal leads (Property Finder, Bayut, Dubizzle),
WhatsApp inbox, inventory as records, offer letters and e-signature.

Evaluate Keystone CRM as a standalone product wedge for brokerages and developers.
Wedge hypothesis: "Most CRMs record what happened; Keystone enforces what is allowed
to happen" (outcome-driven forward-only pipeline, evidence required for Lost/Won).
Traction: [CRM workspaces / paying brokerages / ARR / growth]. Assess whether this
can be a land-and-expand entry point into the rest of the ecosystem, the strongest
evidence to lead with, and the top VC objections (e.g. portal-owned CRM competition).
```

**TrueRentor PMS** — sublease operator / managing agent wedge:

```
/vc-fundraising:pitch-review

Read keystone-hub/COMPANY_CONTEXT.md, focusing on TrueRentor PMS
(https://pms.keystonehub.si): subleases, management contracts, Tawtheeq and DARI
permit gating, renter-signed handovers, post-dated cheques and owner remittances.

Evaluate TrueRentor PMS as a standalone wedge for sublease operators and managing
agents in the UAE/KSA. Wedge hypothesis: "Others store the tenancy; TrueRentor
enforces the legal sequence" (rentable before listed, registration before permit,
signature before handover, collections before remittance). Traction: [PMS
workspaces / units under management / ARR / growth]. Assess regulatory moat,
expansion into KSA/Pakistan, and the strongest ROI story for a managing agent.
```

**Broker Briefcase** — bottom-up / broker-led wedge:

```
/vc-fundraising:pitch-review

Read keystone-hub/COMPANY_CONTEXT.md, focusing on Broker Briefcase
(https://briefcase.keystonehub.si): the broker's portable book of inventory,
leads, clients, landlords and investors that plugs into a brokerage's Keystone CRM.

Evaluate Broker Briefcase as a wedge and as a distribution channel: brokers bring
Briefcase into brokerages, which pulls Keystone CRM in. Who pays, how does it
monetise, and is the "broker owns the book" positioning a movement or a channel
conflict with the brokerage buyer?
```

**Sellbird** — AI outreach add-on:

```
/vc-fundraising:pitch-review

Read keystone-hub/COMPANY_CONTEXT.md, focusing on Sellbird
(https://sellbird.keystonehub.si): approval-first autonomous outbound on the
customer's own AI plan, included for Keystone Hub tenants, working the existing
Keystone /coldcalls list.

Evaluate Sellbird as an expansion/retention lever rather than a standalone pitch.
Does it strengthen the ecosystem story, increase stickiness/NRR, or distract from
the core property-cycle wedge? What's the strongest way to mention it on the
ecosystem slides?
```

### D. Investor Q&A preparation

```
/vc-fundraising:qa-prep

Read keystone-hub/COMPANY_CONTEXT.md.

We are raising [Seed / Series A] for Keystone Hub. Prepare the 10 toughest questions
specific to us, including:
- Why build four apps instead of one suite? Won't focus kill you?
- Why won't Property Finder / Bayut / a government portal build this?
- Is Broker Briefcase a channel or a conflict with brokerages?
- How do you sell across UAE, Saudi Arabia and Pakistan with one team?
- Regulatory risk in Tawtheeq/DARI and data residency.
- Product overlap and whether CRM and PMS share one buyer.
Use my real metrics: [insert traction]. Red-team every answer.
```

### E. Fundraising plan

```
/vc-fundraising:fundraise-plan

Read keystone-hub/COMPANY_CONTEXT.md.

Plan a [Seed / Series A] raise of [$X]M for Keystone Hub starting [month/year].
Current traction: [metrics]. Runway: [months]. Existing relationships: [investors /
warm intros]. Target markets for investors: [UAE / KSA / Pakistan / regional VCs /
global proptech funds]. Score the 13 proof points, identify the single biggest
bottleneck, and give me a week-by-week plan and target-list strategy.
```

### F. Monthly investor update

```
/vc-fundraising:investor-update

Read keystone-hub/COMPANY_CONTEXT.md.

Draft this month's update for Keystone Hub.
Metrics: MRR [$X, +Y% MoM], new workspaces [CRM: n, PMS: n, Briefcase: n],
churn [n%], burn [$X], runway [n months], pipeline [n qualified brokerages].
Wins: [2-3 specific wins]. Misses: [1-2 honest misses]. Asks: [specific intros].
```

### G. Board deck

```
/vc-fundraising:board-deck

Read keystone-hub/COMPANY_CONTEXT.md.

Build the board deck for our [date] board meeting. Metrics since last meeting:
[revenue, growth, burn, runway, per-app workspace counts]. Deep-dive topic:
[choose 1-2: UAE→KSA expansion, CRM vs PMS resource allocation, pricing/packaging
of standalone vs ecosystem bundle, Briefcase go-to-market]. Use the Sequoia
3-hour structure with SCQA deep dives.
```

---

## 3. How each product benefits

| Product | Role in the raise | Commands that help most |
|---|---|---|
| **Keystone Hub (ecosystem)** | The equity story investors actually buy — shared data layer, land-and-expand | `build-narrative`, `pitch-review`, `qa-prep`, `fundraise-plan` |
| **Keystone CRM** | Primary land wedge (brokerages & developers); strongest revenue story to lead with | `pitch-review`, `qa-prep` (portal-competition questions), `investor-update` (CRM metrics) |
| **TrueRentor PMS** | Compliance-heavy recurring-revenue wedge (sublease operators & managing agents); regulatory moat | `pitch-review`, `fundraise-plan` (KSA expansion), `qa-prep` (regulatory questions) |
| **Broker Briefcase** | Distribution wedge: brokers pull CRM into brokerages; "broker owns the book" narrative | `pitch-review` (channel/conflict analysis), `build-narrative` (flywheel) |
| **Sellbird** | Expansion/retention and differentiation story (AI on customer's own plan) | `pitch-review` (as add-on), `investor-update` (NRR / engagement), `board-deck` |
| **Future 5th app** | Optional "second act" slide; keep vague publicly until ready | `board-deck` deep dive, `fundraise-plan` narrative optionality |

---

## 4. Rules of thumb so the output is actually useful

1. **Fill the metrics before prompting.** The agents will not invent numbers for you —
   they will ask, or score you down on Clarity and Traction.
2. **One story, many proofs.** Pitch the ecosystem; use CRM and PMS as concrete proof
   points, not as two separate companies.
3. **Lead with the strongest wedge.** Pick the product with the best real traction
   numbers as the "how we land" slide; the shared platform is the "why we expand" slide.
4. **Ground "Why Now" in a dated event** (UAE regulation, portal API adoption, AI cost
   shift) — the plugin's `narrative-architect` will reject vague "the world is ready" claims.
5. **Revisit monthly.** Run `investor-update` on the same day every month; the
   `investor-relations` skill auto-activates when you mention "investor update" or
   "board deck".
6. **Keep sensitive specifics out of prompts you don't want stored**; this plugin sends
   context to whichever Claude model you are logged into.
