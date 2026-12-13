# voice-banking-archive

Data archive of the voice-banking prototype, taken on 2026-12-13 from the Google Cloud project that hosted it (now deleted). The source GCS bucket held 5,685 data objects (25.7 GB); the Postgres database was exported with `gcloud sql export sql`.

## In this repository

| Path | Contents | Files | Size |
|---|---|---|---|
| `db/voicebanking.sql.gz` | Postgres 16 dump of the `voicebanking` database (calls, transcripts, app state) | 1 | 4.7 MB |
| `voice-evals/state.json`, `voice-evals/state/` | Voice eval run state (latest + snapshots, JSON) | 182 | 64 MB |
| `router/vectors-gemini-embedding-2-768.json` | Intent router embedding vectors | 1 | 8.4 MB |
| `persona-evals/state-latest/` | The 5 newest persona eval snapshots (the full set is in the release) | 5 | 26 MB |
| `recordings/bogazici/`, `recordings/harbor/` | Recordings of web demo calls (.webm/.wav) | 31 | 35 MB |
| `recordings/voice-evals-isbank/`, `recordings/voice-evals-yapikredi/` | Eval call recordings (.wav) | 8 | 52 MB |

## In the release `gcs-2026-12-13`

| Asset | Contents | Source size |
|---|---|---|
| `persona-evals-state.tar.zst.part-*` | All 4,740 persona eval snapshots (`persona-evals/state/`, ~5 MB JSON each, mostly near-duplicate saves); 50 MB compressed | 20.12 GB |
| `recordings-voice-evals.tar.zst.part-*` | `recordings/voice-evals-personas/` (546), `voice-evals-bogazici/` (94), `voice-evals-harbor/` (82): AI-generated persona and eval calls (722 files); 1.84 GB compressed | 5.41 GB |
| `SHA256SUMS-persona`, `SHA256SUMS-recordings` | Checksums of the parts | |

Restore a split archive:

```bash
cat persona-evals-state.tar.zst.part-* | zstd -d --long=27 | tar -xf -
cat recordings-voice-evals.tar.zst.part-* | zstd -d | tar -xf -
```

Restore the database:

```bash
gunzip -c db/voicebanking.sql.gz | psql "$DATABASE_URL"
```
