# DaaT — GitHub Wiki

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The owner’s 12 December deployment scope explicitly declares zero active internal or external connections.
>
> **Version/scope: ** 0.5.0 (local external interoperability boundary). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **Référentiel multilingue :** la cible et le registre des travaux sont distincts des preuves d’implémentation.

- [Architecture multilingue cible](Architecture-multilingue-cible)

**Interopérabilité sans uniformité obligatoire.** DaaT est la frontière de mapping et d’admission de sources externes vers les contrats autorisés de l’écosystème kOA.

**Current snapshot: 0.5.0 — local information bridge candidate (December 7, 2026).** The local Studio and CLI build rights-filtered source-grounded Context Bundles, verify exports and review manually supplied JSON answers. The earlier 0.4.x offline paths remain available. No deployed IK service, automatic ChatGPT transfer, owner approval, Kristal admission or publication. The 89 profiles / 36 families are a research registry, not operational connector certification.

- [[Information-Bridge-0.5.0]] — current local workflow and operator guide.
- [[Context-Bundles-and-Rights]] — artifacts, review and trust boundaries.

## Architecture reading path

[Architecture and authority](03-ARCHITECTURE) · [Process and handoffs](29-PROCESS-AND-HANDOFFS) · [Context Bundles and rights](Context-Bundles-and-Rights)

## Start here — universal data onramp

- [Universal onramp: product and ownership](26-UNIVERSAL-DATA-ONRAMP.md)
- [Source taxonomy and adapters](27-SOURCE-TAXONOMY-AND-REGISTRY.md)
- [Kintsugi / open-source strategy](28-KINTSUGI-OSS-INTEGRATION.md)
- [Processing journey and owner handoffs](29-PROCESS-AND-HANDOFFS.md)
- [Native Kristal standards and provenance](30-KRISTAL-STANDARDS-AND-PROVENANCE.md)
- [Pilots: PDF, Git, bibliography, Acomba](31-PILOT-PLAYBOOKS.md)
- [Threats, negative tests, TCK](32-TEST-AND-THREAT-PLAN.md)
- [Coding roadmap and acceptance gates](33-CODING-ROADMAP.md)
- [Source and owner traceability](34-OWNER-SOURCE-TRACEABILITY.md)
- [36 source-family landscape](35-SOURCE-FAMILY-LANDSCAPE.md)

## Actual implementation and hard boundaries

- [Historical implementation status — v0.3.0](19-IMPLEMENTATION-STATUS.md)
- [Admission/security](20-SECURITY-BOUNDARY.md)
- [Source custody and owner boundaries](25-SOURCE-CUSTODY-BOUNDARY.md)
- [Open decisions](14-OPEN-DECISIONS.md)
- [Coding instructions](AGENTS.md)

## Existing canonical specification

See the [_Sidebar](_Sidebar.md) for pages 00–25, ADRs and contributions. The main owner repository remains **[Daat](https://github.com/Rejean-McCormick/Daat)**; this Wiki is a documentation mirror and never supersedes an approved upstream owner contract.

## Key architectural constraint

DaAT acquires **no authority** to mint KQ/KP/KA/KS identities, to bypass Mediathèque permissions, to publish a Kristal, to replace Interaction-Kernel transport, or to turn optional PROV-O / RO-Crate exports into an alternative canonical model.
