# SignalBench — Architecture & Development Guide

A translation and audio annotation platform with model prediction tracking.

---

## Stack Decisions

| Concern | Choice | Notes |
|---|---|---|
| Frontend | React 18 + TypeScript + Vite | No Next.js / no Vercel |
| Routing | TanStack Router | File-based, type-safe |
| Server state | TanStack Query v5 | |
| Styling | Tailwind CSS + shadcn/ui | Q dark theme (slate + cyan) |
| Linting / formatting | Biome | Replaces ESLint + Prettier |
| Node package manager | pnpm (workspaces) | |
| Backend | Rust — Axum + Tokio | |
| SQL access | SQLx | Compile-time checked queries |
| Object storage | `object_store` crate | S3, Azure Blob, local |
| Python utilities | uv + ruff + ty | Data scripts, eval pipelines |

---

## Pluggable Storage Backends

Storage is split into two orthogonal axes: **metadata** (structured records) and **files** (audio, datasets).

### Metadata backends

| Backend | Use case |
|---|---|
| SQLite | Local development, single-node |
| PostgreSQL | Supabase, Databricks Lakebase, self-hosted |
| Databricks Unity Catalog | Read source Delta tables, write annotation results back |

### File backends

| Backend | Use case |
|---|---|
| Local filesystem | Development |
| AWS S3 | Production default |
| Azure Blob Storage | Enterprise / Azure shops |

Both are selected at startup via `config.toml` / environment variables. The Rust backend exposes them as traits so new backends can be added without touching routes.

```rust
// Metadata storage trait — api/src/storage/meta.rs
#[async_trait]
pub trait MetadataStore: Send + Sync + 'static {
    async fn list_projects(&self) -> Result<Vec<Project>>;
    async fn create_project(&self, input: CreateProject) -> Result<Project>;
    async fn get_project(&self, id: &Uuid) -> Result<Project>;
    async fn create_batch(&self, input: CreateBatch) -> Result<Batch>;
    async fn ingest_items(&self, batch_id: &Uuid, items: Vec<CreateItem>) -> Result<Vec<Item>>;
    async fn get_item(&self, id: &Uuid) -> Result<Item>;
    async fn next_pending_item(&self, batch_id: &Uuid) -> Result<Option<Item>>;
    async fn save_annotation(&self, input: CreateAnnotation) -> Result<Annotation>;
    async fn get_annotations_for_item(&self, item_id: &Uuid) -> Result<Vec<Annotation>>;
    async fn save_prediction(&self, input: CreatePrediction) -> Result<ModelPrediction>;
    async fn list_model_versions(&self, workflow: WorkflowType) -> Result<Vec<ModelVersion>>;
}

// File storage trait — api/src/storage/file.rs
#[async_trait]
pub trait FileStore: Send + Sync + 'static {
    async fn put(&self, key: &str, data: Bytes, content_type: &str) -> Result<String>;
    async fn get(&self, key: &str) -> Result<Bytes>;
    async fn delete(&self, key: &str) -> Result<()>;
    async fn presigned_get(&self, key: &str, ttl: Duration) -> Result<String>;
}
```

---

## Repository Layout

```
SignalBench/
├── web/                        # React + Vite frontend
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── biome.json              # per-app Biome config (extends root)
│   ├── index.html
│   ├── tailwind.config.ts
│   ├── postcss.config.ts
│   └── src/
│       ├── main.tsx
│       ├── router.tsx          # TanStack Router root
│       ├── routes/             # file-based route tree
│       │   ├── __root.tsx      # root layout (nav, theme)
│       │   ├── index.tsx       # dashboard
│       │   ├── projects/
│       │   │   ├── index.tsx
│       │   │   ├── new.tsx
│       │   │   └── $projectId/
│       │   │       ├── index.tsx
│       │   │       └── batches/
│       │   │           └── $batchId/
│       │   │               ├── index.tsx
│       │   │               └── annotate/
│       │   │                   └── $itemId.tsx   # annotation view
│       │   ├── models/
│       │   │   ├── index.tsx
│       │   │   └── $modelId.tsx
│       │   └── analytics/
│       │       └── index.tsx
│       ├── components/
│       │   ├── ui/             # shadcn/ui primitives
│       │   ├── layout/
│       │   │   ├── AppShell.tsx
│       │   │   ├── Sidebar.tsx
│       │   │   └── TopNav.tsx
│       │   ├── annotation/
│       │   │   ├── AnnotationShell.tsx       # fullscreen wrapper
│       │   │   ├── AnnotationDispatcher.tsx  # routes workflowType → component
│       │   │   ├── ItemNavBar.tsx            # prev/next/skip/save
│       │   │   ├── ModelPredictionPanel.tsx  # collapsible sidebar
│       │   │   ├── workflows/
│       │   │   │   ├── MTPairsAnnotator.tsx
│       │   │   │   ├── MQMAnnotator.tsx
│       │   │   │   ├── GECPostEditor.tsx
│       │   │   │   ├── ClientVoiceEditor.tsx
│       │   │   │   ├── AudioDiarizer.tsx
│       │   │   │   ├── LanguageIDAnnotator.tsx
│       │   │   │   ├── SpeakerRoleAnnotator.tsx
│       │   │   │   ├── TranscriptionAnnotator.tsx
│       │   │   │   ├── NERAnnotator.tsx
│       │   │   │   └── SummarizationAnnotator.tsx
│       │   │   └── shared/
│       │   │       ├── TextHighlighter.tsx   # span selection (QE, GEC, NER)
│       │   │       ├── MQMErrorPicker.tsx    # taxonomy tree + severity
│       │   │       ├── AudioPlayer.tsx       # Wavesurfer wrapper
│       │   │       ├── WaveformEditor.tsx    # Wavesurfer + regions
│       │   │       └── CitationLinker.tsx    # timestamp picker (summarization)
│       │   └── analytics/
│       │       ├── AgreementMatrix.tsx
│       │       └── MQMDistributionChart.tsx
│       ├── lib/
│       │   ├── api.ts          # typed fetch client (uses TanStack Query)
│       │   ├── mqm.ts          # MQM 2.0 taxonomy + score formula
│       │   └── utils.ts        # cn(), etc.
│       └── types/
│           └── workflows.ts    # WorkflowType + all I/O shapes (see below)
│
├── api/                        # Rust — Axum backend
│   ├── Cargo.toml
│   ├── config.toml.example
│   └── src/
│       ├── main.rs
│       ├── config.rs           # parse config.toml / env
│       ├── error.rs            # AppError → axum IntoResponse
│       ├── state.rs            # AppState { meta: Arc<dyn MetadataStore>, files: Arc<dyn FileStore> }
│       ├── routes/
│       │   ├── mod.rs
│       │   ├── projects.rs
│       │   ├── batches.rs
│       │   ├── items.rs
│       │   ├── annotations.rs
│       │   ├── predictions.rs
│       │   ├── models.rs
│       │   ├── upload.rs
│       │   └── analytics.rs
│       ├── models/             # domain types (serde + sqlx FromRow)
│       │   ├── mod.rs
│       │   ├── project.rs
│       │   ├── batch.rs
│       │   ├── item.rs
│       │   ├── annotation.rs
│       │   ├── prediction.rs
│       │   └── workflow.rs     # WorkflowType enum + payload shapes
│       └── storage/
│           ├── mod.rs          # MetadataStore + FileStore traits
│           ├── meta/
│           │   ├── sqlite.rs
│           │   ├── postgres.rs      # Supabase, Lakebase, plain PG
│           │   └── databricks.rs    # Unity Catalog REST API
│           └── file/
│               ├── local.rs
│               ├── s3.rs
│               └── azure_blob.rs
│
├── scripts/                    # Python utilities
│   ├── pyproject.toml          # managed by uv
│   └── src/
│       ├── ingest/             # batch data ingestion scripts
│       ├── eval/               # model evaluation / IAA metrics
│       └── export/             # export annotations to JSONL / Delta
│
├── migrations/                 # SQLx migration files (SQL, not ORM-generated)
│   ├── 0001_initial.sql
│   └── ...
│
├── pnpm-workspace.yaml
├── package.json                # root workspace (biome, scripts)
├── biome.json                  # root Biome config
├── .env.example
└── CLAUDE.md
```

---

## Backend Config (`config.toml`)

```toml
[server]
host = "0.0.0.0"
port = 3001
cors_origins = ["http://localhost:5173"]

[storage.metadata]
backend = "sqlite"            # "sqlite" | "postgres" | "databricks"

[storage.metadata.sqlite]
database_url = "sqlite:./dev.db"

[storage.metadata.postgres]
# Used for Supabase, Databricks Lakebase, or plain Postgres
connection_string = "postgresql://user:pass@host:5432/dbname"
max_connections = 10

[storage.metadata.databricks]
host = "adb-xxxx.azuredatabricks.net"
token = "${DATABRICKS_TOKEN}"
catalog = "main"
schema = "signalbench"
http_path = "/sql/1.0/warehouses/xxxx"

[storage.files]
backend = "local"             # "local" | "s3" | "azure_blob"

[storage.files.local]
base_path = "./uploads"

[storage.files.s3]
bucket = "signalbench-assets"
region = "us-east-1"
# Uses AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY from env

[storage.files.azure_blob]
account = "signalbenchstorage"
container = "assets"
# Uses AZURE_STORAGE_KEY from env
```

---

## Data Model (SQL — `migrations/0001_initial.sql`)

```sql
CREATE TABLE projects (
  id           TEXT PRIMARY KEY,
  name         TEXT NOT NULL,
  description  TEXT,
  workflow_type TEXT NOT NULL,
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE batches (
  id          TEXT PRIMARY KEY,
  project_id  TEXT NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  name        TEXT NOT NULL,
  status      TEXT NOT NULL DEFAULT 'pending',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE items (
  id              TEXT PRIMARY KEY,
  batch_id        TEXT NOT NULL REFERENCES batches(id) ON DELETE CASCADE,
  external_id     TEXT,
  workflow_type   TEXT NOT NULL,
  input_payload   TEXT NOT NULL,  -- JSON
  audio_file_url  TEXT,
  audio_duration  REAL,
  status          TEXT NOT NULL DEFAULT 'pending',
  created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_items_batch_status ON items(batch_id, status);

CREATE TABLE model_versions (
  id            TEXT PRIMARY KEY,
  name          TEXT NOT NULL,
  provider      TEXT,
  workflow_type TEXT NOT NULL,
  metadata      TEXT,           -- JSON
  created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(name, workflow_type)
);

CREATE TABLE annotations (
  id              TEXT PRIMARY KEY,
  item_id         TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  annotator_id    TEXT,
  workflow_type   TEXT NOT NULL,
  output_payload  TEXT NOT NULL,  -- JSON
  duration_sec    REAL,
  is_gold         BOOLEAN NOT NULL DEFAULT 0,
  created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_annotations_item ON annotations(item_id);

CREATE TABLE model_predictions (
  id               TEXT PRIMARY KEY,
  item_id          TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  model_version_id TEXT NOT NULL REFERENCES model_versions(id),
  workflow_type    TEXT NOT NULL,
  output_payload   TEXT NOT NULL,   -- JSON, same shape as annotations.output_payload
  confidence_score REAL,
  latency_ms       INTEGER,
  created_at       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(item_id, model_version_id)
);
CREATE INDEX idx_predictions_workflow ON model_predictions(workflow_type);
```

`input_payload` and `output_payload` are JSON strings validated by the Rust backend using serde + workflow-specific structs.

---

## Workflow Payload Shapes (TypeScript — `web/src/types/workflows.ts`)

```ts
export type WorkflowType =
  | 'MT_PAIRS'
  | 'QUALITY_ESTIMATION'
  | 'GEC_POST_EDITING'
  | 'CLIENT_VOICE'
  | 'AUDIO_DIARIZATION'
  | 'LANGUAGE_ID'
  | 'SPEAKER_ROLE_ID'
  | 'TRANSCRIPTION'
  | 'NER'
  | 'SUMMARIZATION'

// ── Shared primitives ──────────────────────────────────────────────────────

export interface TextSpan { start: number; end: number; text: string }
export interface TimeSpan { startSec: number; endSec: number }

// ── 1. MT Pairs ───────────────────────────────────────────────────────────

export interface MTPairsInput {
  sourceText: string; sourceLang: string
  targetText: string; targetLang: string
}
export interface MTPairsOutput {
  adequacyScore: 1|2|3|4|5
  fluencyScore:  1|2|3|4|5
  overallScore:  1|2|3|4|5
  notes?: string
}

// ── 2. Quality Estimation (MQM 2.0) ──────────────────────────────────────

export type MQMSeverity = 'critical' | 'major' | 'minor' | 'neutral'
export interface MQMError {
  id: string; span: TextSpan; category: string
  severity: MQMSeverity; comment?: string
}
export interface QEInput  { sourceText: string; sourceLang: string; mtOutput: string; targetLang: string }
export interface QEOutput { errors: MQMError[]; overallSeverity: MQMSeverity; mqmScore: number }

// ── 3. GEC Post-Editing ───────────────────────────────────────────────────

export interface GECInput  { sourceText: string; qeOutput: string; errorSpans: MQMError[]; targetLang: string }
export interface GECOutput {
  corrections: Array<{ originalSpan: TextSpan; correctedText: string; errorType: string; severity: MQMSeverity }>
  finalText: string; notes?: string
}

// ── 4. Client Voice ───────────────────────────────────────────────────────

export interface ClientProfile {
  clientName: string; toneAttributes: string[]
  glossary?: Record<string,string>; avoidTerms?: string[]
}
export interface ClientVoiceInput  { sourceText: string; mtOutput: string; qeOutput: string; apeOutput: string; clientProfile: ClientProfile; targetLang: string }
export interface ClientVoiceOutput { editedSegment: string; changesLog: Array<{original: string; edited: string; reason: string}>; toneComplianceScore: 1|2|3|4|5 }

// ── 5. Audio Diarization ──────────────────────────────────────────────────

export interface DiarizedSegment { speakerId: string; timeSpan: TimeSpan }
export interface AudioDiarizationInput  { audioFileUrl: string; audioDurationSec: number }
export interface AudioDiarizationOutput { segments: DiarizedSegment[]; speakerCount: number }

// ── 6. Language ID ────────────────────────────────────────────────────────

export interface LanguageIDInput  { audioFileUrl: string; segments: DiarizedSegment[] }
export interface LanguageIDOutput { segmentLanguages: Array<{ speakerId: string; timeSpan: TimeSpan; languageCode: string; confidence: number }> }

// ── 7. Speaker Role ID ────────────────────────────────────────────────────

export interface SpeakerRoleIDInput  { audioFileUrl: string; segments: DiarizedSegment[]; segmentLanguages: LanguageIDOutput['segmentLanguages'] }
export interface SpeakerRoleIDOutput { speakerRoles: Array<{ speakerId: string; role: string; confidence: 'certain'|'probable'|'possible' }> }

// ── 8. Transcription ──────────────────────────────────────────────────────

export interface TranscriptionInput  { audioFileUrl: string; segments: DiarizedSegment[]; segmentLanguages: LanguageIDOutput['segmentLanguages'] }
export interface TranscriptionOutput { transcript: Array<{ speakerId: string; timeSpan: TimeSpan; text: string; languageCode: string }> }

// ── 9. NER ────────────────────────────────────────────────────────────────

export interface NERInput  { fullTranscript: TranscriptionOutput['transcript']; targetLang: string }
export interface NEREntity { text: string; entityType: string; evidenceSpans: Array<TextSpan & { utteranceIndex: number }> }
export interface NEROutput { entities: NEREntity[] }

// ── 10. Transcript Summarization ─────────────────────────────────────────

export interface SummarizationInput  { fullTranscript: TranscriptionOutput['transcript']; summaryType: 'abstractive'|'extractive'; targetLength: 'short'|'medium'|'long' }
export interface Citation { text: string; speakerId: string; timeSpan: TimeSpan }
export interface SummarizationOutput { summary: string; citations: Citation[]; keyPoints: string[] }
```

---

## MQM 2.0 Taxonomy (`web/src/lib/mqm.ts`)

```ts
export interface MQMNode { id: string; label: string; description: string; children?: MQMNode[] }

export const MQM_TAXONOMY: MQMNode[] = [
  { id: 'accuracy', label: 'Accuracy', description: 'Target does not accurately reflect source', children: [
    { id: 'accuracy.addition', label: 'Addition', description: 'Info added that is not in source' },
    { id: 'accuracy.mistranslation', label: 'Mistranslation', description: 'Inaccurate rendering of source meaning' },
    { id: 'accuracy.mistranslation.named_entity', label: 'Named Entity', description: 'Named entity mis-handled' },
    { id: 'accuracy.omission', label: 'Omission', description: 'Source content missing from target' },
    { id: 'accuracy.overtranslation', label: 'Overtranslation', description: 'More specific than source warrants' },
    { id: 'accuracy.undertranslation', label: 'Undertranslation', description: 'Less specific than source' },
    { id: 'accuracy.do_not_translate', label: 'Do Not Translate', description: 'Should have stayed in source language' },
  ]},
  { id: 'fluency', label: 'Fluency', description: 'Form/content issues independent of source', children: [
    { id: 'fluency.grammar', label: 'Grammar', description: 'Grammatical ill-formedness', children: [
      { id: 'fluency.grammar.agreement', label: 'Agreement', description: 'Grammatical agreement error' },
      { id: 'fluency.grammar.word_form', label: 'Word Form', description: 'Wrong morphological form' },
      { id: 'fluency.grammar.word_order', label: 'Word Order', description: 'Words/phrases in wrong position' },
    ]},
    { id: 'fluency.punctuation', label: 'Punctuation', description: 'Incorrect punctuation for target language' },
    { id: 'fluency.register', label: 'Register', description: 'Wrong register (formal/informal)' },
    { id: 'fluency.spelling', label: 'Spelling', description: 'Spelling or capitalization error' },
    { id: 'fluency.unintelligible', label: 'Unintelligible', description: 'Content is incomprehensible' },
  ]},
  { id: 'locale_convention', label: 'Locale Convention', description: 'Locale-specific formatting not followed', children: [
    { id: 'locale_convention.address_format',   label: 'Address Format',   description: 'Address format incorrect for locale' },
    { id: 'locale_convention.currency_format',  label: 'Currency Format',  description: 'Currency format incorrect' },
    { id: 'locale_convention.date_format',      label: 'Date Format',      description: 'Date format incorrect for locale' },
    { id: 'locale_convention.number_format',    label: 'Number Format',    description: 'Number format incorrect' },
    { id: 'locale_convention.telephone_format', label: 'Telephone Format', description: 'Phone number format incorrect' },
    { id: 'locale_convention.time_format',      label: 'Time Format',      description: 'Time format incorrect for locale' },
  ]},
  { id: 'terminology', label: 'Terminology', description: 'Term used inconsistently or incorrectly', children: [
    { id: 'terminology.inappropriate_for_domain', label: 'Inappropriate for Domain', description: 'Term not suited to domain' },
    { id: 'terminology.inconsistent', label: 'Inconsistent', description: 'Term used inconsistently in document' },
  ]},
  { id: 'style', label: 'Style', description: 'Stylistically inappropriate content', children: [
    { id: 'style.awkward', label: 'Awkward', description: 'Comprehensible but reads unnaturally' },
    { id: 'style.unidiomatic', label: 'Unidiomatic', description: 'Does not reflect idiomatic target language' },
  ]},
  { id: 'non_translation', label: 'Non-Translation', description: 'Segment is not a translation of source' },
  { id: 'other', label: 'Other', description: 'Does not fit any category above' },
]

export const MQM_SEVERITY_WEIGHTS = { critical: 25, major: 5, minor: 1, neutral: 0 } as const
export type MQMSeverity = keyof typeof MQM_SEVERITY_WEIGHTS

export function computeMQMScore(errors: {severity: MQMSeverity}[], wordCount: number): number {
  const penalty = errors.reduce((s, e) => s + MQM_SEVERITY_WEIGHTS[e.severity], 0)
  return wordCount > 0 ? (penalty / wordCount) * 100 : penalty
}

// Flat lookup by id
export const MQM_FLAT: Record<string, Omit<MQMNode,'children'>> = {}
;(function flatten(nodes: MQMNode[]) {
  for (const { children, ...rest } of nodes) { MQM_FLAT[rest.id] = rest; if (children) flatten(children) }
})(MQM_TAXONOMY)
```

---

## API Routes (Rust — Axum)

All responses: `{ data: T } | { error: string }`.

| Method | Path | Handler |
|---|---|---|
| GET | `/api/projects` | list projects |
| POST | `/api/projects` | create project |
| GET | `/api/projects/:id` | get project + batch list |
| PATCH | `/api/projects/:id` | update |
| POST | `/api/batches` | create batch |
| POST | `/api/batches/:id/items` | bulk ingest items (JSON array) |
| GET | `/api/batches/:id` | batch detail + item counts |
| GET | `/api/items/:id` | item + annotations + predictions |
| GET | `/api/items/:id/next` | next pending item in same batch |
| POST | `/api/annotations` | save annotation `{ item_id, output_payload }` |
| PATCH | `/api/annotations/:id` | update annotation |
| POST | `/api/model-versions` | register model version |
| POST | `/api/predictions` | upload model prediction |
| GET | `/api/analytics/agreement?batch_id=` | IAA metrics |
| GET | `/api/analytics/mqm?project_id=` | MQM distribution |
| POST | `/api/upload/audio` | multipart upload → `{ url, duration_sec }` |

---

## Rust Crates (`api/Cargo.toml`)

```toml
[dependencies]
axum          = { version = "0.7", features = ["multipart"] }
tokio         = { version = "1",   features = ["full"] }
tower         = "0.4"
tower-http    = { version = "0.5", features = ["cors", "trace"] }
serde         = { version = "1",   features = ["derive"] }
serde_json    = "1"
sqlx          = { version = "0.8", features = ["runtime-tokio-rustls", "sqlite", "postgres", "uuid", "chrono", "json"] }
uuid          = { version = "1",   features = ["v4", "serde"] }
chrono        = { version = "0.4", features = ["serde"] }
anyhow        = "1"
thiserror     = "1"
tracing       = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
config        = "0.14"
async-trait   = "0.1"
object_store  = { version = "0.11", features = ["aws", "azure"] }
bytes         = "1"
```

---

## Python Scripts (`scripts/pyproject.toml`)

```toml
[project]
name = "signalbench-scripts"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "httpx",          # API client
  "pandas",
  "pyarrow",        # Delta / Parquet
  "databricks-sdk",
  "boto3",          # S3
  "azure-storage-blob",
  "rich",           # CLI output
]

[tool.ruff]
line-length = 100
[tool.ruff.lint]
select = ["E","F","I","UP","B"]

[tool.ty]
# type checker config
```

---

## Q Theme Design Tokens (Tailwind)

```
background:     slate-950  (#020617)   ← page bg
surface:        slate-900  (#0f172a)   ← card / panel bg
surface-raised: slate-800  (#1e293b)   ← popover / dropdown
border:         slate-700  (#334155)
text-primary:   slate-50   (#f8fafc)
text-secondary: slate-400  (#94a3b8)
accent:         cyan-500   (#06b6d4)
accent-hover:   cyan-400   (#22d3ee)
accent-muted:   cyan-950   (#083344)
error:          rose-500   (#f43f5e)
warning:        amber-400  (#fbbf24)
success:        emerald-500(#10b981)
```

MQM severity badges: critical → rose-500, major → amber-400, minor → sky-400, neutral → slate-500.

---

## Build Phases

| Phase | Deliverable | Unblocks |
|---|---|---|
| **0** | Repo scaffold: pnpm workspace, Vite+React, Axum, Biome, Tailwind Q theme, SQL migrations, dev.db | Everything |
| **1** | MT Pairs end-to-end: project/batch/item CRUD + annotation UI | UI patterns, storage contract |
| **2** | MQM span annotator: TextHighlighter + MQM error picker | GEC, NER |
| **3** | GEC Post-Editor | Client Voice |
| **4** | Client Voice editor | |
| **5** | Audio player infra + Diarization | Language ID, Role ID, Transcription |
| **6** | Language ID + Speaker Role labelers | Transcription |
| **7** | Transcription + NER | Summarization |
| **8** | Transcript Summarization | |
| **9** | Model prediction CRUD + comparison panel | |
| **10** | Analytics: IAA, MQM distribution, WER/DER dashboards | |

---

## Development

```bash
# Frontend
cd web && pnpm install && pnpm dev     # http://localhost:5173

# Backend
cd api && cargo run                    # http://localhost:3001

# Python scripts
cd scripts && uv sync && uv run python -m ingest.batch --help

# DB migrations
cd api && cargo sqlx migrate run
```
