# Changelog

## 1.0.0-prod — 2026-05-31

- Hardened to v1.0-prod per squad doctrine; member of the EnergyTech vertical 6-pack.
- Spec-component repo (no Pages deploy required); AGPL-3.0-or-later, synthetic example data only.
- Pulse universe entry not applicable (no custom subdomain).



## [0.1] — 2026-05-30

### Added

- Initial profile.
- **20-category grid-asset data taxonomy** spanning SCADA real-time telemetry, EMS state estimator I/O, generator dispatch, load forecast I/O, AMI meter readings, OMS records, market bid + clearing, protective relay settings, transmission switching orders, pipeline pressure/flow + control, BCSI per CIP-011, CIP-014 physical-security records, rate-class design, customer billing, critical-medical-equipment household registry, EV charging session data, DR participant data, EE program enrollment, cyber security event logs.
- **5-tier `bes_cyber_system_categorization` taxonomy** (HIGH/MEDIUM/LOW/NONE/PHYSICAL-SECURITY-PERIMETER-ONLY per CIP-002-5.1a) — same enum as the sibling audit-stream's `resource.bes_cyber_system_categorization` and the sibling Incident Card's required field. Typed cross-repo binding.
- **3-code `ot_it_boundary` taxonomy** (OT / IT / OT-IT-CROSSING) — same enum cross-bound to audit-stream and Incident Card.
- **12 protection levels with 7 EnergyTech-unique**: bes-categorization-gated, bes-categorization-gated-and-write-locked, ot-it-data-diode-required, ot-it-data-diode-required-and-write-locked, bcsi-protected-cip-011, physical-security-perimeter-gated, medical-baseline-tokenized-with-flag.
- **5 EnergyTech-unique runtime invariants** the vault contract enforces:
  - bes-categorization-firewall (no cross-tier access)
  - ot-it-data-diode-enforcement (asymmetric OT→IT flow, IT→OT forbidden by default)
  - no-training-data-use on BCSI
  - BCSI handling per CIP-011 with vendor attestation
  - critical-medical-equipment flag preservation while tokenizing identity
- 9-basis consent_basis taxonomy including EnergyTech-specific: utility-customer-tariff-acceptance, state-puc-prudency-review-binding, ferc-order-binding, nerc-reliability-standard-required, tsa-security-directive-required, doe-eo-14028-baseline-implementation, critical-medical-equipment-customer-registration.
- 8-field retention envelope including EnergyTech-specific: nerc-cip-011-bcsi-handling-baseline, ferc-form-715-retention-baseline, tariff-cost-recovery-retention-baseline, post-incident-retention-extension-cip-008, critical-medical-equipment-registry-perpetual-retention-while-enrolled.
- 12 vendor due diligence required artifacts including EnergyTech-specific: nerc-cip-013-3-supply-chain-attestation, bes-categorization-tier-attestation, ot-it-boundary-attestation, no-training-on-BCSI and no-training-on-PII clauses (separate), e-isac-incident-coordination-attestation, tsa-pipeline-cybersecurity-attestation, doe-eo-14028-implementation, supply-chain-of-supply-chain-disclosure-post-solarwinds, vendor-personnel-security-attestation-cip-004.
- ed25519 signature REQUIRED. 6-event-kind audit-stream emission convention including bes_categorization_reassigned + ot_it_boundary_crossing_attempted + bcsi_access_authorized + bcsi_access_denied.
- Canonical example: Continental Grid Operator (CGO) × VendorE GridSense v6.x — closes the EnergyTech 6-pack reference loop.

### Not yet

- NRC nuclear plant data overlay (10 CFR 73.54 — separate regime).
- Microgrid / DERMS data category overlay.
- Cross-border pipeline / grid data overlay (Canada CER + Mexico CRE).
- BESS (Battery Energy Storage System) operational data overlay.
- Hydroelectric dam data overlay (FERC dam safety regime).