# Contract shapes in the snapshot

**Reference snapshot: 7 December 2026.** Local mapping and information-bridge shapes; prototype/example schemas are not generic IK ingress grants.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](04-CONTRACTS-AND-VERSIONS) · [Home](Home)

## `contracts/daat/adapter-manifest.schema.json`

SHA-256: `d6bf60fa5a485de91bbbd70cfee9cf0ce75cb159cd40fccac671ab011ca5fa8f`

- `$id`: `"urn:daat:offline-adapter-manifest:0.1.0-prototype"`
- `title`: `"Local DaaT adapter declaration; NOT an IK profile"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="daat.local-adapter/0.1.0-prototype" |
| `id` | yes | type="string"; pattern="^[a-z][a-z0-9_.-]{2,80}$" |
| `version` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `kind` | yes | type="string"; pattern="^[a-z][a-z0-9_.-]{2,80}$" |
| `lane` | yes | enum=["L1","L2","L3","L4","L5","L6","L7","L8"] |
| `family_ids` | yes | type="array"; minItems=1; uniqueItems=true; items: type="string" |
| `read_only` | yes | const=true |
| `implementation` | yes | enum=["built_in","trusted_host_worker"] |
| `source_rights_required` | yes | const=true |
| `description` | yes | type="string"; minLength=8; maxLength=500 |
| `external_component` | no | type=["string","null"]; maxLength=160 |
| `approved_owner_profile` | no | type=["string","null"]; const=null |

## `contracts/daat/mapping-profile.schema.json`

SHA-256: `acf5b4f7a4a365c7fd2e1c5a5b9bb832450e04d00893e649984a88d3951c3f12`

- `$id`: `"https://example.invalid/daat/mapping-profile/0.2.0-draft"`
- `title`: `"DaaT local mapping manifest (DRAFT, non-IK)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="daat.mapping-profile/0.2.0-draft" |
| `id` | yes | type="string"; pattern="^[a-z][a-z0-9_-]{2,79}$" |
| `version` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `capabilities` | yes | type="array"; minItems=1; uniqueItems=true; items: type="string" |
| `source_contract` | yes | $ref="#/$defs/contract" |
| `target_contract` | yes | $ref="#/$defs/contract" |
| `field_policy` | yes | type="object"; additionalProperties=false |
| `rules` | yes | type="array"; minItems=1; maxItems=200; items: type="object" |
| `golden_input` | no | type="string" |
| `golden_expected` | no | type="string" |

Named definitions: `contract`.

## `contracts/daat/kristal-review-handoff.prototype.schema.json`

SHA-256: `8342334a8f43ad835b19fb2fd6501a03a4a46c6565f521d421ebfd1744868eff`

- `$id`: `"urn:daat:prototype:kristal-review-handoff:0.1.0"`
- `title`: `"DaaT local Kristal review handoff (NOT owner-adopted IK/Kit wire contract)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="daat.kristal-review-handoff/0.1.0-prototype" |
| `state` | yes | const="offline_noncanonical_review_transfer_not_approved_ingress" |
| `source` | yes | type="object" |
| `preview_sha256` | yes | $ref="#/$defs/sha256" |
| `review_sha256` | yes | $ref="#/$defs/sha256" |
| `reviewer_assertion_unverified` | yes | type="string"; minLength=1 |
| `purpose` | yes | type="string"; minLength=1 |
| `submitted_candidates` | yes | type="array"; items: $ref="#/$defs/candidate" |
| `submitted_count` | yes | type="integer"; minimum=0 |
| `unreviewed_count` | yes | type="integer"; minimum=0 |
| `rejected_or_deferred_count` | yes | type="integer"; minimum=0 |
| `source_data_copied` | yes | type="boolean" |
| `recipient_roles` | yes | const=["Kristalizer (review proposal)","diK (lexical/crosswalk proposals)","Kristal Authoring Kit (separate approved admission)"] |
| `prohibited_effects` | yes | const=["mint_KQ_KP_KA_KS","activate","publish","write_owner_workspace"] |
| `required_admissions` | yes | const=["source_custody_permission","authenticated_reviewer","reviewed_semantic_mapping","owner_adopted_versioned_contract","exact_framework_and_kit_pins","receiving_owner_validation"] |
| `owner_contract` | yes | type="null" |
| `owner_approval` | yes | type="null" |
| `ik_ingress_approved` | yes | const=false |
| `publication_authorized` | yes | const=false |
| `handoff_sha256` | yes | $ref="#/$defs/sha256" |

Named definitions: `sha256`, `candidate`.

## `docs/pont-information/schemas/context-bundle.example.schema.json`

SHA-256: `63fb2fc54bf2e87ed2ef5230b0f97532eb882beae754153307e3d427ca633ebb`

- `$id`: `"https://example.invalid/daat/docs/context-bundle.example.schema.json"`
- `title`: `"DaaT Context Bundle — illustrative local draft (NOT IK, NOT Kristal)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `manifest` | yes | type="object"; additionalProperties=false |
| `scope` | yes | type="object"; additionalProperties=false |
| `sources` | yes | type="array"; minItems=1; items: type="object" |
| `fragments` | yes | type="array"; items: type="object" |
| `uncertainties` | yes | type="array"; items: type="string" |
| `disclosure` | yes | type="object"; additionalProperties=false |
| `prompts` | yes | type="array"; items: type="object" |
| `validation` | yes | type="object"; additionalProperties=false |
| `normalized_records` | no | type="array"; items: type="object" |
| `relations` | no | type="array"; items: type="object" |

## `docs/pont-information/schemas/source-job.local.schema.json`

SHA-256: `e13c31eec00bb09dd71784a7eb22610725d85b85434153f425ef5713a591662a`

- `$id`: `"https://example.invalid/daat/source-job.local.schema.json"`
- `title`: `"DaaT source job — local proposed interface, not owner contract"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `question` | yes | type="string"; minLength=1; maxLength=800 |
| `language` | no | type="string"; minLength=2; maxLength=8 |
| `max_context_chars` | no | type="integer"; minimum=1000; maximum=5000000 |
| `sources` | yes | type="array"; minItems=1; maxItems=500; items: type="object" |
