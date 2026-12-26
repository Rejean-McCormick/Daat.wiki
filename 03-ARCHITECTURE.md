# Architecture and authority placement

> **Current code — 0.5.1 (24 December 2026):** See [Local information bridge](Information-Bridge-0.5.0), [Context Bundles and rights](Context-Bundles-and-Rights) and [0.5.1 validation](Release-Validation-0.5.1). Earlier baseline and target specifications below remain historical or proposed; they do not prove deployment or owner-approved connectivity.

## Two distinct lanes in the 0.5.0 source tree

The previous mapping/admission tools are preserved; the new **information bridge** is a local context-preparation lane. Do not route its output into the older Kristal chain simply because both live in one package.

```text
Explicit source selection and rights declaration
  -> bounded ingestion / source revision / locators
  -> normalized records, fragments and candidate links
  -> disclosure-filtered context selection
  -> local JSON + Markdown + prompt + integrity report
  -> manually transferred AI prompt (optional)
  -> untrusted JSON response, citation verification, human review
  X no Kristal admission, activation or publication
```

| Implementation area | Code path under `src/daat/` | Boundary |
|---|---|---|
| Studio and CLI | `information_bridge/gui.py`, `information_bridge/cli.py` | Operator selection; no browser session collection |
| Registry, ingestion and collection | `information_bridge/registry.py`, `ingest.py`, `collection.py` (same directory) | Local sources and explicit imports; registry is not access authority |
| Network, office and batching | `information_bridge/network.py`, `office.py`, `batching.py` | Generic bounded ports and parsing, not provider-certified connectors |
| Context and AI review | `information_bridge/context.py`, `ai_review.py` | Local output and response verification, not scientific truth |
| Sync and diagnostics | `information_bridge/sync.py`, `diagnostic.py` | Local metadata/checkpoints, not an owner scheduler |

The target host identity/PEP, source custody and owner connectors are separate authorities. The new context schema is local/proposed, not an adopted IK wire contract. [Information Bridge 0.5.0](Information-Bridge-0.5.0) describes the usable path; the target diagram below remains a design reference.

**Source basis (7 December snapshot):** `Daat/docs/pont-information/02-ARCHITECTURE-ET-RESPONSABILITES.md`; `Daat/docs/pont-information/IMPLEMENTATION-0.5.0.md`; `Daat/src/daat/information_bridge/gui.py`; `Daat/src/daat/information_bridge/cli.py`; `Daat/src/daat/information_bridge/registry.py`; `Daat/src/daat/information_bridge/ingest.py`; `Daat/src/daat/information_bridge/collection.py`; `Daat/src/daat/information_bridge/network.py`; `Daat/src/daat/information_bridge/office.py`; `Daat/src/daat/information_bridge/batching.py`; `Daat/src/daat/information_bridge/context.py`; `Daat/src/daat/information_bridge/ai_review.py`; `Daat/src/daat/information_bridge/sync.py`; `Daat/src/daat/information_bridge/diagnostic.py`. Source inspection only; no fresh test run.

## Target logical picture (PROPOSAL)

```text
                         SHARED CONTRACTS & TCK
                     (owned by IK/Kristal/other domains)
                                |            ^
       +------------------------+------------+--------------------+
       |                        |                                 |
  External App A          External App B                       Native Apps
  (native-shaped)         (foreign-shaped)                  (Orgo/Ekole/etc.)
       |                        |                                 |
 Minimal DaaT profile    DaaT mapping pack                         |
       |                        |                                 |
       +------ DaaT boundary --+                                 |
                      |                                           |
         authenticate / validate / authorize                       |
         transform ONLY if needed / measure                        |
                      |                                           |
                      +---------- Interaction Kernel -------------+
                                      |
                            owner-native interfaces
                               Kristal / Orgo / ...
```

**Existing factual scope:** IK documents DaaT as its boundary **in front of Kristal/Kristall**. Generalized foreign-to-ecosystem participation is a new architectural direction; implement only via compatible versioned extension profiles, not by widening the old `kristal.build.request/2.0.0` semantics.

## Logical components (not necessarily separate services)

| Component | Owns | May not own |
|---|---|---|
| Adapter/profile registry | Metadata and pinned references to reviewed mapping packs | Source of truth for foreign data |
| Contract resolver | Integrity-verified refs to upstream versions | Forks of canonical contracts |
| Admission facade | Authenticating via configured trust providers, authorization decision based on receiver rules | Global IAM/IdP |
| Mapping engine | Pure transformation under reviewed profile | Semantic recognition/authority |
| Alignment evaluator | Contract diffs, transform inventory, loss inventory, conformance results | Application quality ratings |
| Connector port | Calls owner-native interface with minimum permissions | Owner's operational tables |
| Receipt emitter | IK-compatible receipts/events | Another message bus |
| Optional delivery journal | Local correlation/idempotency/retry/recovery metadata | Long-term document/media storage |
| Diagnostics | Privacy-safe trace and metrics | User content surveillance |

## Ports-and-adapters shape

```text
                 +---------------------------+
    IK Envelope ->| Admission port            |
                 | Verify profile + authority |
                 +-------------+-------------+
                               |
                               v
                  ContractPin + MappingProfile
                               |
                      deterministic mapping
                               |
                               v
                  NativeConnectorPort.invoke()
                               |
                        owner interface
                               |
                               v
                 Output contract validation
                               |
                               v
                   IK Receipt + ArtifactRef
```

Suggested interfaces, *not already present as shipped code*:

```python
class MappingProfile(Protocol):
    id: str
    version: str
    def transform(self, source: Mapping, context: Mapping) -> Mapping: ...

class ContractResolver(Protocol):
    def verify_pins(self, contract_set: str, digests: Mapping) -> None: ...

class AdmissionPort(Protocol):
    def authenticate_and_authorize(self, interaction: Mapping) -> Mapping: ...

class NativeConnectorPort(Protocol):
    def invoke(self, operation: str, validated_input: Mapping) -> Mapping: ...
```

Do not replace the upstream `execute_build(envelope, manifest, mapping, kristal)` signature merely to look like these examples. Build a compatibility wrapper or propose an IK PR if necessary.

## Three integration modes

**Mode A — Aligned:** sender payload already matches required domain-native schema. No meaning conversion. Perform authn/authz/admission/schema checks; transport reference; return receipts.

**Mode B — Adapted:** source has a different shape or vocabulary. Apply a reviewed and pinned profile, with field-by-field provenance, loss disclosures and tests.

**Mode C — Incompatible:** mandatory semantics are absent, authority cannot be proven, or unsafe loss is unavoidable. Reject (or quarantine for developer review, **not** silently deliver); return actionable error.

## Ownership and tenancy

- Tenant isolation exists at source, receiver and DaaT journal if any. No cross-tenant profile lookup by default.
- Provenance and source owner are immutable along the conversion chain.
- DaaT does not generate business state transitions in Orgo or grade pupils in Ekole.
- Read-only contract caches are versioned by digest and treated as untrusted until verified.
- Generic DaaT accepts external systems through IK; the downstream owner's own access check is still mandatory. Trust is not transitive.

## Deployment strategy

Default to **library + CLI + IK adapter**. Add a long-running ingress service only if the current IK delivery architecture requires one; its transport shape, authentication mechanism and hosting topology require a separate ADR. Never create a public unauthenticated endpoint simply because a demo needs a URL.

## Authority table

| Decision | Owner |
|---|---|
| Is this participant authenticated? | Identity/trust provider + receiver verification |
| Can this operation run for this tenant? | Receiver authorization policy |
| Which IK profile is permitted? | IK and relevant profile owner |
| Which schema defines a `kristal_state`? | Kristal |
| Are two external IDs semantically equivalent? | Domain authority/Kristal mapping process |
| Is a workflow task complete? | Orgo |
| Is a learning objective mastered? | Ekole + authorized validation rules |
| Which declared conversion runs? | Reviewed DaaT mapping profile |
| What is the visible adaptation burden? | DaaT alignment evaluator under documented method |
