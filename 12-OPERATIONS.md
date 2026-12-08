# Operations, observability and rollback

## Local execution and inspection (0.5.0, source FR)

> Source: `docs/pont-information/IMPLEMENTATION-0.5.0.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Exécuter et inspecter

Sous Windows, double-cliquer sur `LANCER_DAAT_PONT_INFORMATION.pyw` dans `C:\mycode\Interaction-Kernel\Daat`. Python/Tkinter doivent être installés; `pythonw.exe` évite la console de lancement. Ajouter les sources dans l'onglet **Sources**, confirmer explicitement les permissions, fournir la question et choisir le dossier de sortie. L’application ne contacte pas Medium, PhilPapers, ChatGPT ou un autre serveur et ne recueille aucune session de navigateur.

CLI dans le dépôt après installation (`pip install -e '.[dev,pdf]'` ; `pypdf` optionnel) :

```bash
python -m daat.information_bridge.cli catalog --query phil
python -m daat.information_bridge.cli plan --platform medium
python -m daat.information_bridge.cli diagnose
python -m daat.information_bridge.cli build --job examples/information-bridge/example-job.json --root examples/information-bridge --out /tmp/daat-demo-export
python -m daat.information_bridge.cli verify --dir /tmp/daat-demo-export
python -m daat.information_bridge.cli response-template --dir /tmp/daat-demo-export
python -m daat.information_bridge.cli build-batch --job examples/information-bridge/example-job.json --root examples/information-bridge --out /tmp/daat-demo-shards
```

L'exemple utilise **uniquement des données fictives**, avec déclarations de droits fictives. Il ne doit jamais servir comme preuve de permission pour une vraie publication. Sur Windows, remplacer `/tmp` par un dossier de sortie choisi **hors du dépôt**; chaque export demande un dossier neuf. La GUI collecte directement la sélection en mémoire; elle n’enregistre pas le texte collé dans un manifeste temporaire. Elle prend aussi en charge l’ajout multi-fichiers avec droits explicitement déclarés, la vérification de la réponse JSON de ChatGPT, un prompt de correction et l’export local d’un audit non canonique. Chaque dossier exporte en plus `feedback.json` et `FEEDBACK-DAAT.md` pour les constats actionnables.

## Default footprint

Ship DaaT first as **local library + CLI + IK integration adapter**, not a new online platform. A persistent service is an optional later deployment choice. Never presume public Internet exposure. Host, tenant and trust settings belong to the deployment owner.

## Observability model

Allowed structured fields: `interaction_id`, `correlation_id`, `receiver`, `profile_id/version`, mapping pack digest, target owner, tenant pseudonym or internal opaque ID, status, error code, duration, retry count and transform summary counts.

Disallowed by default: document bodies, credentials, student personal data, private artifact locators, unredacted foreign identifiers, protected knowledge content and owner-private policies.

Metrics:

- `admission_requests_total{profile,status}`;
- `mapping_failures_total{reason}`;
- `native_call_duration_seconds{capability}`;
- `receipt_delivery_failures_total` (if exposed by IK integration);
- `artifact_integrity_failures_total`;
- `alignment_reports_total{method_version}`;
- `unsupported_versions_total{profile}`;
- `replay_conflicts_total`.

Do not use highly cardinal labels such as student IDs, artifact IDs or raw tenant secrets.

## Alerts and actions

| Signal | Meaning | Action |
|---|---|---|
| Spike in unauthorized submissions | Threat or misconfiguration | Inspect issuer/audience/tenant, block if necessary |
| Digest mismatch | Tamper or stale pins | Quarantine, verify owner release |
| Mapping ambiguity surge | Changed foreign shape | Disable affected mapping version, request owner decision |
| Native call timeout/retry growth | Dependency incident | Rate-limit, recover via idempotency/correlation |
| Artifact output invalid | Semantic contract failure | Do not emit ready, owner escalation |
| Alignment burden suddenly drops | Could be true alignment or hidden transform | Compare actual fixture semantics and changed scope |
| Log leak | Privacy incident | Suspend risky logging, rotate credentials, follow owner incident plan |

## Change control

Pin mapping profiles immutably. Record source and target contract digests, capability scope and approval. Use staged canary against synthetic fixtures, then test owner environment, then broader rollout if authorized. A new mapping cannot silently replace an old version while durable operations remain in flight.

## Rollback

Rollback executable code and mapping profile **together** to a tested pair. Keep existing idempotency processing record so rollback does not replay effects. If source schema changed, rollback may be unsafe; stop and require a new mapped profile instead of lossy conversion.

## Failure recovery runbook

1. Identify `correlation_id`, profile, mapping pin and tenant scope from safe logs.
2. Verify current trust/authorization status before retry.
3. Determine whether native owner has acted using owner-native correlation.
4. If not acted and retryable, resume with same source snapshot/profile pin; if acted, reconcile and emit missing receipt rather than reinvoking.
5. Preserve owner artifact references and state.
6. Document incident and add negative fixture before reopening affected capability.

## Disaster recovery

Only journal metadata needs recovery. Source artifacts and Kristal materializations remain with their owners. Rebuild alignment reports from pinned contracts, fixtures and mapping manifests. Never advertise DaaT as a source data backup.
