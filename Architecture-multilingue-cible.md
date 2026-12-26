> English translation of the owner target-design snapshot of 7 December 2026.

# DaaT — Target multilingual architecture

**Development guide — completed target design, not an implementation claim.** Adaptation tasks and verification remain separate in the [multilingual adaptation register](Registre-adaptations-multilingues). Historical evidence and contracts remain valid within their stated scope. Cross-repository reference: kOA Digital Ecosystem, `docs/2-Technical-Reference/40-integration/multilingual/ARCHITECTURE_MULTILINGUE_REFERENCE.md`.

## Role and boundaries

**Admission and mapping.** Admit and map sources according to profiles; preserve text, source language, IDs, provenance and candidate matches. No new canonical or lexical authority is created.

Interfaces and partners: IK, Kristals, diK and EncyKlopedia. These are logical relationships; no mandatory network coupling or direct calls to every system are implied. Owner contracts, explicitly pinned and adapted, govern exchanges.

## Common multilingual contract

**Language is a representation, not an identity.** Objects, assertions, roles, rules, references and permissions retain their IDs and revisions when language changes. Distinguish: (1) UI locale and messages, (2) knowledge/term language (diK), (3) source text language, (4) grammatical or editorial realization language (SemantiK/GF/Spek). These dimensions may differ. Product-specific UI labels belong in its i18n resources, not a competing semantic dictionary.

Profiles are **6 languages** (`fr en es it fi de`), **14 languages** (the six plus `nl sv da no nn et af pt`), **80 languages** (configurable selection), and **all languages**. Application profiles are explicit commitments per surface, not technical ceilings. Applications may consume additional languages when their contracts, resources and gates allow it. diK compilation profiles do not bear application names. `mul` is outside quotas; `nb` is an auxiliary code for `no`, and `nn` remains distinct. Preserve variants and scripts; retain traceability of the exact source code and authorized normalized locale. Use UTF-8, BCP 47 application locales, direction handling, localized number/date/unit formatting, sorting and search. Never treat a normalized form as identity evidence.

For semantic references, the diK adapter resolves: exact preferred label under provenance policy → authorized variant (including `no`→`nb`, `mul` only where generic is applicable) → italicized `en` in a non-English display → explicit absence. The result retains full identity, revision, requested/effective language, mode, value type, provenance, status and rights. An alias or description is not a preferred label. English fallback is never stored as a local translation. Uncompiled resources, denied access, I/O unavailability and genuine gaps are distinct. Structured values (dates, measures, coordinates, references, IDs, `novalue`/`somevalue`) have their own rendering; do not invent words. Lexical fallback does not apply to whole sentences or documents: missing realization blocks publication or is explicitly unavailable.

Attested, curated, reconstructed, candidate and generated texts remain distinct; exact same-meaning links may be reused without repeated review, but homographs are not equated. Cache keys and manifests pin identity, revisions, language, policy, scope and dictionary version. Public or offline mode uses an authorized, minimal, immutable projection; no direct private-database access or implicit publication. Error identifiers, security decisions and computations are independent of their human wording.

## Repository acceptance criteria

Test homograph mapping and localized values, rejection of unsupported equivalence and traceable receipts. Each language has independent resources and qualification tests; contract tests alone certify neither a language nor a release.

## Owner documents to read

- `AGENTS.md`, `README.md`, `docs/ai/AI_CONTEXT.md`, `docs/ai/INDEX.md`
- `docs/03-ARCHITECTURE.md`, `docs/04-CONTRACTS-AND-VERSIONS.md`
- `docs/DIK_ARCHITECTURE_CIBLE_2026-11-28.md`, `wiki/03-ARCHITECTURE.md`, `wiki/04-CONTRACTS-AND-VERSIONS.md`
