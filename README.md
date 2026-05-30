# grid-asset-data-vault-contract-profile

> **EnergyTech Decision Card vault contract profile — Spec #6 of the EnergyTech 6-pack.** The design-innovation centerpiece: typed cross-repo binding for the `bes_cyber_system_categorization` + `ot_it_boundary` taxonomies — the SAME enums that appear REQUIRED on every event in the sibling [`grid-decision-record-audit-stream`](https://github.com/mizcausevic-dev/grid-decision-record-audit-stream) and every card in the sibling [`grid-operations-incident-card-profile`](https://github.com/mizcausevic-dev/grid-operations-incident-card-profile).

Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com).

> Status: v0.1 draft. Profile at [`profile.json`](./profile.json).

## What this profile is

A **profile of the [AI Procurement Decision Card v0.3](https://github.com/mizcausevic-dev/ai-procurement-decision-spec) vault-contract surface** scoped to grid-asset data. Names what tokenized / redacted / pseudonymized / cleartext access an AI tool may have to each data category, under which NERC CIP / TSA / FERC / state-PUC basis, with what retention envelope, BES tier authorization, and OT/IT boundary controls.

A utility's Decision Card published with this profile binds:
- the AI vendor's product (via `ai_tool_card_url`)
- the utility-vendor MSA (via the `engagement-or-master-services-agreement` consent basis)
- the per-category BES tier + OT/IT side (driving the sibling audit-stream's `resource.bes_cyber_system_categorization` + `resource.ot_it_boundary`)
- the per-category protection level (gating access)

## 20 data categories × 5 BES tiers × 3 OT/IT codes × 12 protection levels

**BES tiers (5) — same enum across all three EnergyTech repos that need it.** No other vertical carries critical-infrastructure tier as a first-class field.

| Tier | Drives |
| --- | --- |
| `HIGH-IMPACT` | Human-operator-in-loop on any AI-recommended action |
| `MEDIUM-IMPACT` | Within-control-area-only AI access |
| `LOW-IMPACT` | Logging required |
| `NONE-APPLICABLE` | IT / customer / market data |
| `PHYSICAL-SECURITY-PERIMETER-ONLY` | CIP-014 critical asset access |

**OT/IT codes (3):** `OT` · `IT` · `OT-IT-CROSSING` (requires data-diode controls).

**5 EnergyTech-unique runtime invariants** that the vault contract enforces:

1. **bes-categorization-firewall** — AI tool MUST NOT access HIGH-IMPACT data if authorized only for MEDIUM or LOW tier.
2. **ot-it-data-diode-enforcement** — OT → IT data flow REQUIRES certified data diode; IT → OT is FORBIDDEN by default (asymmetric flow control).
3. **no-training-data-use on BCSI** — vendor contract MUST forbid training on data tagged `bcsi-protected-cip-011`. Default vendor terms are INCOMPATIBLE with this profile for BCSI.
4. **bes-cyber-system-information-handling-cip-011** — BCSI access REQUIRES vendor attestation of CIP-011 controls.
5. **critical-medical-equipment-flag-preservation** — when tokenizing the critical-medical-equipment household registry, the flag must be preserved alongside the opaque identity so outage-prioritization AI tools can honor the registry without learning who the customer is.

**7 EnergyTech-unique protection levels** (out of 12 total):

- `bes-categorization-gated`
- `bes-categorization-gated-and-write-locked` — protective relay settings, transmission switching orders
- `ot-it-data-diode-required` — pipeline pressure/flow telemetry
- `ot-it-data-diode-required-and-write-locked` — pipeline control commands
- `bcsi-protected-cip-011` — BES Cyber System Information
- `physical-security-perimeter-gated` — CIP-014 critical asset records
- `medical-baseline-tokenized-with-flag` — only place in the Suite where a per-record flag remains accessible alongside an opaque identity

## Canonical example anchor (closes the 6-pack loop)

- **Buyer:** Continental Grid Operator (CGO) — regional transmission organization
- **Vendor / AI system:** VendorE GridSense v6.x — predictive load forecasting + outage detection
- **Decision Card URI pattern:** `https://cgo.example/.well-known/decisions/CGO-DEC-2026-GRID-NNNN.json`

Same buyer + vendor referenced by all five sibling specs in the EnergyTech 6-pack — the canonical example closes the reference loop.

## Vendor due diligence (12 required artifacts)

Includes EnergyTech-specific:
- `nerc-cip-013-3-supply-chain-attestation`
- `bes-categorization-tier-attestation` — vendor declares which BES tier they're authorized for
- `ot-it-boundary-attestation`
- `no-training-data-use-on-bcsi-contract-clause-signed`
- `no-training-data-use-on-customer-pii-contract-clause-signed`
- `e-isac-incident-coordination-attestation` — vendor will engage with E-ISAC during incidents
- `tsa-pipeline-cybersecurity-attestation-if-pipeline-scope`
- `doe-eo-14028-implementation-attestation`
- `supply-chain-of-supply-chain-disclosure-post-solarwinds` — vendors-of-vendors transparency
- `vendor-personnel-security-attestation-cip-004`

## Required retention envelope fields (8)

EnergyTech-specific:
- `nerc-cip-011-bcsi-handling-baseline`
- `ferc-form-715-retention-baseline`
- `tariff-cost-recovery-retention-baseline`
- `post-incident-retention-extension-cip-008` — extends retention when CIP-008 incident in flight
- `critical-medical-equipment-registry-perpetual-retention-while-enrolled`

## ed25519 signature REQUIRED

Decision Card is the machine-readable companion to the utility-vendor MSA. Signature establishes the utility CISO + reliability officer attestation, and satisfies the CIP-013-3 supply-chain attestation chain-of-custody requirement.

## Use

```bash
# Validate the profile is well-formed
node -e "JSON.parse(require('fs').readFileSync('profile.json','utf8'))"
```

## Composes with

- [`ai-procurement-decision-spec`](https://github.com/mizcausevic-dev/ai-procurement-decision-spec) — upstream Decision Card v0.3 spec
- [`grid-decision-record-audit-stream`](https://github.com/mizcausevic-dev/grid-decision-record-audit-stream) — `resource.bes_cyber_system_categorization` + `resource.ot_it_boundary` are bound to this profile's taxonomies
- [`grid-operations-incident-card-profile`](https://github.com/mizcausevic-dev/grid-operations-incident-card-profile) — same fields REQUIRED on every Incident Card
- [`nerc-cip-readiness-evidence-bundle`](https://github.com/mizcausevic-dev/nerc-cip-readiness-evidence-bundle) — compliance Evidence Bundle
- [`grid-operator-bias-coverage-lab`](https://github.com/mizcausevic-dev/grid-operator-bias-coverage-lab) — bias Evidence Bundle
- [`state-puc-ai-disclosure-tracker`](https://github.com/mizcausevic-dev/state-puc-ai-disclosure-tracker) — state PUC lifecycle tracker
- [Kinetic Gain Protocol Suite](https://suite.kineticgain.com) — umbrella

## Compliance posture

**Vault-contract-readiness scaffolding** for utilities + ISO/RTOs + pipeline operators + AI vendors. Publishing a Decision Card with this profile is evidence of program maturity, not certification that an AI product is NERC CIP compliant, TSA SD-attested, FERC Order 2222 conformant, or state-PUC prudency-approved. Per the standing public-language guardrail across the Suite.

## License

Profile + supporting documentation: MIT.
