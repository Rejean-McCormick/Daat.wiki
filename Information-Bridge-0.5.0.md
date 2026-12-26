# DaaT 0.5.1 — local information bridge

The page URL is retained for existing links. Version 0.5.1 adds the package version and dated owner deployment declaration to the readiness report; it does not add a provider connection. See [release validation](Release-Validation-0.5.1).

**Pre-production local candidate, not a deployed IK runtime.** DaaT provides a non-Kristal workflow for preparing source-grounded ChatGPT context. The source registry has 89 research profiles in 36 families; this is not 89 working or owner-approved integrations.

## Windows Studio

Run `LANCER_DAAT_PONT_INFORMATION.pyw` with Python/Tkinter installed. Select source kinds and files or paste text, declare rights explicitly, enter a question, choose a fresh output directory. Multi-file import and manually pasted answer review are supported. No browser session capture, automatic ChatGPT transfer or owner permission grant.

## CLI (from installed checkout)

```bash
python -m daat.information_bridge.cli catalog --query phil
python -m daat.information_bridge.cli plan --platform medium
python -m daat.information_bridge.cli diagnose
python -m daat.information_bridge.cli build --job examples/information-bridge/example-job.json --root examples/information-bridge --out /tmp/daat-demo-export
python -m daat.information_bridge.cli verify --dir /tmp/daat-demo-export
python -m daat.information_bridge.cli response-template --dir /tmp/daat-demo-export
python -m daat.information_bridge.cli build-batch --job examples/information-bridge/example-job.json --root examples/information-bridge --out /tmp/daat-demo-shards
```

Use a new output directory outside the repository; replace `/tmp` on Windows. The example data and rights are fictitious. Install dependencies according to `pyproject.toml`; the PDF reader is optional. Local bounded office and email readers do not execute macros. Optional owner-gated generic JSON/RSS/OAI routes do not imply vendor connector approval.

## Command reference and failure model

| Command | Required | Optional / defaults |
| --- | --- | --- |
| `catalog` | — | `--query` (default ) |
| `plan` | `--platform` | `--desired` (default reference_only) |
| `build` | `--job`, `--root`, `--out` | — |
| `build-batch` | `--job`, `--root`, `--out` | — |
| `verify` | `--dir` | — |
| `review-response` | `--dir`, `--response` | `--save-to` |
| `response-template` | `--dir` | — |
| `diagnose` | — | `--dir` |

A job is a bounded JSON object (`question`, `language`, `sources`, optional `max_context_chars`). The reader limits its JSON input to 6,000,000 bytes and accepts 1–500 sources. Each source has registered `platform_id`, `external_id`, `revision`, `content_kind` and an explicit rights object. Reference-only items cannot have `text` or `path`; other items supply exactly one of those. The default requested context budget is 70,000 characters. The root is the explicitly supplied local input root.

### Review a manually supplied answer

```bash
python -m daat.information_bridge.cli review-response --dir EXPORT_DIR --response ANSWER.json
```

The CLI first verifies the exported bundle and only then validates the answer. `--save-to NEW_REVIEW_DIR` stores unsigned feedback, not a new source or a signed approval. `response-template` also verifies the export before printing the prompt. A failure returns exit code 2 and JSON status `ERROR` with `no_remote_write: true`; a zero exit code indicates the local operation completed, not that a response is true or disclosure is authorized.

The build result declares `disclosed: false`, `authority: none`, and `review: required`. Batch outputs partition the context; they do not elevate the authority of their contents.

## Qualification

The 0.5.0 changelog reports 357 local tests; the 24 December 0.5.1 campaign is documented separately on [the validation page](Release-Validation-0.5.1); this is historical reported evidence, not a rerun of this snapshot or certification of the external profiles. Legacy 0.4.x tools are retained but not invoked by the new workflow. See [[Context-Bundles-and-Rights]].

## Snapshot sources

- `docs/pont-information/IMPLEMENTATION-0.5.0.md`
- `CHANGELOG.md`
- `src/daat/information_bridge/cli.py`
- `src/daat/information_bridge/gui.py`
- `pyproject.toml`
