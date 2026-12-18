---
name: check-compatibility
description: Check whether different versions of an API, event, file format, schema, or client work together. Use before a rolling upgrade, data migration, rollback, or contract change that may affect older readers or writers.
---

# Check compatibility

Identify the old and new contracts, who writes or sends data, who reads it, and which versions can actually coexist. Use versioned code, schemas, examples, or a known baseline. If a version is missing, identify the unknown and keep any recommendation conditional.

1. Compare field names, required values, defaults, units, accepted ranges, and meaning. Check behavior for absent, unknown, null, and previously stored values where relevant. Look for silent changes even when parsing succeeds.
2. Build a small matrix with the writer or sender as rows and reader or receiver as columns. Cover old → old, old → new, new → old, and new → new when applicable. For request/response protocols, check both directions. Explain any excluded pair.
3. Replay representative payloads against actual readers in isolation when possible. Check the final observable result, including side effects. A successful response or an acknowledgment alone can hide lost data. Name the last effect you actually observed. A simulated send list cannot establish real delivery. Mark each pairing **Works**, **Breaks**, or **Unknown** and indicate tested versus inferred results.
4. Derive deployment order from the failing combinations. Then walk backward through rollback, including queued messages, replay, and data written by the new version. State what must drain, remain readable, or be converted before removing compatibility. Flag irreversible transitions.

Give the decision and conditions in the user's language, followed by the matrix, evidence, and the shortest safe upgrade and rollback sequence. If no safe sequence is established, identify the blocker. Do not deploy or migrate live data as part of this check.
