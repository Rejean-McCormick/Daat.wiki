# Context Bundles, rights and human review

Rights and provenance are checked independently from the availability of source bytes. A registry entry, metadata record or downloaded file is not permission to disclose it. The operator explicitly selects sources and declares rights; the prompt includes only eligible source fragments.

| File | Purpose |
|---|---|
| `context-bundle.json`, `context.md` | Structured and readable context |
| `prompt-chatgpt.md` | Manually transferred source-grounded prompt |
| `sources.csv`, `disclosure-report.json` | Provenance and disclosure status |
| `integrity.json` | Local verification |
| `feedback.json`, `FEEDBACK-DAAT.md` | Machine/human feedback for the individual context |

The Studio's answer-review tab checks a manually supplied JSON response, including exact-citation validation, and may produce a correction prompt and separate unsigned noncanonical audit draft. This does not validate scientific claims or grant owner approval. Rights must be reviewed separately for real materials. Optional generic HTTPS/JSON/RSS/OAI access is owner-controlled, not permission to scrape or copy.

Code boundaries: `information_bridge/ingest.py`, `office.py`, `context.py`, `network.py`, `batching.py`, `ai_review.py`. This workflow does not create or admit Kristals, mint KQ/KP identities, bypass Mediathèque, invoke old Kristal commands or publish. See [[Information-Bridge-0.5.0]].

## Verification and review procedure

1. Select an explicitly authorized source set and record distinct rights for reading, copying, retaining, transforming and disclosure. Exclude expired/revoked or unpermitted fragments.
2. Build into a new output directory. Treat extraction as potentially lossy for rich formats. Review source locators, transformations and omissions before sharing.
3. Run `python -m daat.information_bridge.cli verify --dir <export>` locally; file digests establish integrity, not signer identity or real legal rights.
4. Generate `response-template --dir <export>` and manually supply the response to the Studio. The AI response is untrusted. Exact citation verification and refusal of canonical IDs do not prove the interpretation true.
5. Record `feedback.json` and `FEEDBACK-DAAT.md` and retain a noncanonical audit. No automatic ChatGPT transfer, Kristal build, or publication is triggered.

`build-batch` is a bounded local partitioning path, not a production job scheduler. Metadata checkpoints are tenant-specific; the host must still qualify actual provider permissions, egress and storage. The documented 160 target tasks / 674 design test cases are not a passed-test count.

**Source basis (7 December snapshot):** `Daat/docs/pont-information/IMPLEMENTATION-0.5.0.md`; `Daat/src/daat/information_bridge/context.py`; `Daat/src/daat/information_bridge/ai_review.py`; `Daat/src/daat/information_bridge/cli.py`. Source inspection only; no fresh test run.

## Snapshot sources

- `RELEASE-VALIDATION-0.5.0.md`
- `docs/pont-information/IMPLEMENTATION-0.5.0.md`
- `src/daat/information_bridge/ai_review.py`
- `src/daat/information_bridge/context.py`
