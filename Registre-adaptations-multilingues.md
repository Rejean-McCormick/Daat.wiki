# DaaT — Multilingual adaptation register

Source: partial kOA documentation export of 30 November 2026 UTC; no tasks are closed by this translation. This is separate from the [target architecture](Architecture-multilingue-cible). No exhaustive executable audit was performed. Findings are documentary and require code inspection and testing. Referenced paths are input documents, not alleged defective code.

| ID | Priority | Status | Work |
|---|---|---|---|
| ML-DAAT-01 | P0 | Verify / adapt | Verify envelopes and profiles; adapt language fields by version without altering admission rules. |
| ML-DAAT-02 | P1 | Verify | Map language consumption points and language/ID/revision fields; reuse owner contracts and the diK adapter where concepts exist, without artificial diK dependence. |
| ML-DAAT-03 | P1 | Qualify | Test homograph mapping and localized values, rejection of unsupported equivalence and traceable receipts. |

## Completion conditions

1. Inspect actual implementations, tests and owner schemas; specify paths and functions and identify existing compliance. For content/specification repositories, adapt owner metadata and tooling upstream rather than creating unnecessary local code.
2. If a contract must evolve, prepare an owner revision and fixtures. Do not implicitly change a pin, lock, permission, publication or identity.
3. Implement only confirmed gaps; test supported profiles and at least one out-of-profile language for extensible products. Do not claim grammatical validation of 80 languages.
4. Record evidence, versions, outcomes and scope. Close tasks only after verification; no automatic release status.

## Source documents to review

- `AGENTS.md`, `README.md`, `docs/ai/AI_CONTEXT.md`, `docs/ai/INDEX.md`
- `docs/03-ARCHITECTURE.md`, `docs/04-CONTRACTS-AND-VERSIONS.md`
- `docs/DIK_ARCHITECTURE_CIBLE_2026-11-28.md`, `wiki/03-ARCHITECTURE.md`, `wiki/04-CONTRACTS-AND-VERSIONS.md`
