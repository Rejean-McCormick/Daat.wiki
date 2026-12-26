# DaaT 0.5.1 — Local validation, 24 December 2026

**Status:** pre-production local candidate. Daat_Diag 1.4.2 (testfix and B21 fix) and Daat 0.5.1 were installed and exercised on the maintainer’s Windows checkout on 24 December 2026. This is a dated local observation, not a release certification or independent production qualification.

## Verified outcomes

| Evidence | Result | Scope |
|---|---|---|
| Daat_Diag internal regression tests | 46/46 successful | Diagnostic implementation and evidence consistency |
| Daat readiness metadata regression tests | 3/3 successful | Code version, dated declaration and CLI JSON |
| Pinned contract verification | 9 files verified | Existing Kristal 6.0.0 baseline; no automatic v7 reconciliation |
| Relative Markdown links | 213 validated | Owner checkout at installation, before this documentation update |
| Local Daat campaign | **WARN**, exit code 0 | 7 PASS, 2 WARN, 0 FAIL; 9 levels |
| Registry coverage | 89 profiles, 36 families | Research inventory, not operational connector count |

The complete diagnostic suite D14 ran locally; its WARN records the limits of shadow-copy tests. No native pytest count is asserted here because the supplied latest campaign console did not enumerate test totals. B20 WARN distinguishes catalogue entries from working connectors.

| Level | Verdict | Meaning |
|---|---|---|
| N00 | PASS | Distribution integrity |
| N01 | PASS | Target checkout context |
| D14 | WARN | Local tests; no hostile-code sandbox or live Kit/IK/Konfid qualification |
| B20 | WARN | Research registry, no connector certification |
| B21 | PASS | Readiness JSON alignment; route planning and default denial |
| B22 | PASS | Local context import and export integrity |
| B23 | PASS | Permissions, revocation, expiry and path controls |
| B24 | PASS | Citation verification and invented-response rejection |
| B25 | PASS | Batch partitioning and loss controls |

Campaign identifier: `20261224T203731Z-500c5e32`. Collection identifier: `20261224T203853Z-733c4ba4`. Source: maintainer-supplied PowerShell output of the 24 December installation and campaign. Raw reports remain private; identifiers are not signatures or independent attestations. Git publication was not demonstrated by the supplied record.

## What changed in 0.5.1

The `diagnose` command reports `product_name: Daat`, `product_version: 0.5.1` and a separate `deployment_declaration`. The existing `connection_observation` still reports no live observation (active_connections is null). The 12 December 2026 owner declaration records zero active connections; it is not a live measurement. The current diagnostic invokes `diagnose` without the unsupported `--summary` option and captures the complete bounded JSON report.

## Limits and next steps

- No live external or internal integration, provider authorization, remote transfer, canonical admission or production release has been qualified by this campaign.
- The 357 tests recorded in the 0.5.0 historical changelog remain historical; do not add them to current test counts.
- Two central collection anomalies remain historical issues: a missing/oversized prior Daat summary and a Konnaxion report hash mismatch. They are not local B21 failures and must not be hidden by deleting evidence.
- The source-manifest discrepancies predating 0.5.1 still require a separate owner review on the actual checkout.
- Do not alter approved upstream contract pins or treat a successful local test as a certification.
