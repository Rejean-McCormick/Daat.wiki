# Specification precedence and document status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The deployment policy distinguishes local tools and manual workflows, reference or historical Kristal v6/prototype links, and actual active connections; only the latter count as deployment. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **Current code — 0.5.1 (24 December 2026):** See [Local information bridge](Information-Bridge-0.5.0), [Context Bundles and rights](Context-Bundles-and-Rights) and [0.5.1 validation](Release-Validation-0.5.1). Earlier baseline and target specifications below remain historical or proposed; they do not prove deployment or owner-approved connectivity.

**Release:** `0.1.0-draft` (2026-10-12)  
**Nature:** historical v0.1 specification baseline; v0.3.0 offline Python library/CLI status is recorded in [19](19-IMPLEMENTATION-STATUS.md).

## Normative precedence

1. Actual accepted owner contracts and ADRs in the upstream project (IK, Kristal, relevant receiver).
2. Subsequently accepted DaaT ADRs if compatible with upstream owners.
3. DaaT source baseline and invariants.
4. Proposed DaaT specifications and planned behavior.
5. Examples, diagrams and illustrations.

Statements tagged `PROPOSAL` are targets, not claims of implemented code. The word **MUST** in a proposal means 'must hold if implementing that proposal', not that upstream has already adopted it.

## Blocking compatibility questions

- Existing IK v7 design pin draft.3.1 vs Kristal snapshot draft.3.2.
- Generic non-Kristal capability requires new owner-reviewed IK Profile.
- Authentication/trust and runtime/deployment model not selected.
- Exact DaaT mapping schema not yet implemented or owner approved.

Do not select versions or authorities by guesswork.

<!-- daat-universal-onramp-wiki-2026-11-13 -->
## Onramp documentation baseline — 2026-11-13

Pages [26–35](26-UNIVERSAL-DATA-ONRAMP.md) and [proposed ADR-0004](ADR-0004-UNIVERSAL-ONRAMP-KINTSUGI.md) describe a future, owner-governed universal source-data onramp. They do not adopt new IK ingress profiles, change approved Kristal schemas, grant semantic or publication authority, or claim operational connectors. Historical release `0.1.0-draft` above is not the v0.3.0 library version.
