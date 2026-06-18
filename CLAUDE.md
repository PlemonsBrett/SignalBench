# SignalBench — Architecture & Development Guide

A translation and audio annotation platform with model prediction tracking.

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | Next.js 14 (App Router) + TypeScript | Full-stack, SSR, API routes in one repo |
| UI | Tailwind CSS + shadcn/ui | Rapid composition, accessible primitives |
| Theme | Dark "Q theme" (slate + teal/cyan) | Professional annotation tooling aesthetic |
| Database | Prisma + SQLite (`./dev.db`) | Zero-config local dev, swap to Postgres in prod |
| Audio | Wavesurfer.js | Waveform rendering + region/segment annotation |
| Forms | react-hook-form + zod | Type-safe validation |
| State | React Context + SWR | Simple enough for current scope |

---

## Directory Structure

```
SignalBench/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout (Q theme, nav)
│   ├── page.tsx                  # Dashboard
│   ├── projects/
│   │   ├── page.tsx              # Project list
│   │   ├── new/page.tsx          # Create project
│   │   └── [projectId]/
│   │       ├── page.tsx          # Project detail + task queue
│   │       └── tasks/
│   │           └── [taskId]/
│   │               └── page.tsx  # Annotation interface (routes to correct workflow)
│   ├── models/
│   │   ├── page.tsx              # Model versions list
│   │   └── [modelId]/page.tsx    # Model detail + prediction accuracy
│   └── api/
│       ├── projects/route.ts
│       ├── projects/[id]/route.ts
│       ├── tasks/route.ts
│       ├── tasks/[id]/route.ts
│       ├── annotations/route.ts
│       ├── annotations/[id]/route.ts
│       ├── models/route.ts
│       └── predictions/route.ts
│
├── components/
│   ├── ui/                       # shadcn/ui generated components
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   └── Sidebar.tsx
│   ├── workflows/                # One component per annotation type
│   │   ├── MTPairs.tsx           # Workflow 1
│   │   ├── MQMAnnotator.tsx      # Workflow 2
│   │   ├── GECPostEditor.tsx     # Workflow 3
│   │   ├── ClientVoiceEditor.tsx # Workflow 4
│   │   ├── AudioDiarizer.tsx     # Workflow 5
│   │   ├── LanguageIdentifier.tsx # Workflow 6
│   │   ├── SpeakerRoleLabeler.tsx # Workflow 7
│   │   ├── Transcriber.tsx       # Workflow 8
│   │   ├── NERAnnotator.tsx      # Workflow 9
│   │   └── TranscriptSummarizer.tsx # Workflow 10
│   ├── shared/
│   │   ├── SpanHighlighter.tsx   # Reusable text span selection
│   │   ├── AudioPlayer.tsx       # Wavesurfer wrapper
│   │   ├── TaskNav.tsx           # Prev/Next task navigation
│   │   └── PredictionPanel.tsx   # Model prediction sidebar
│   └── dashboard/
│       ├── ProjectCard.tsx
│       └── MetricsChart.tsx
│
├── lib/
│   ├── db.ts                     # Prisma client singleton
│   ├── mqm.ts                    # MQM 2.0 taxonomy constant
│   └── types.ts                  # Shared TypeScript types
│
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
│
└── public/
    └── audio/                    # Sample audio files for dev
```

---

## Data Model (Prisma Schema)

### Core Entities

```prisma
model Project {
  id          String   @id @default(cuid())
  name        String
  description String?
  workflowType WorkflowType
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  tasks       Task[]
  clientProfile ClientProfile?  // for workflow 4
}

model Task {
  id          String   @id @default(cuid())
  projectId   String
  project     Project  @relation(fields: [projectId], references: [id])
  status      TaskStatus @default(PENDING)
  payload     Json     // workflow-specific input data
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  annotations Annotation[]
  predictions ModelPrediction[]
}

model Annotation {
  id         String   @id @default(cuid())
  taskId     String
  task       Task     @relation(fields: [taskId], references: [id])
  annotatorId String?
  data       Json     // workflow-specific annotation output
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
}

model ModelVersion {
  id          String   @id @default(cuid())
  name        String
  version     String
  workflowType WorkflowType
  description String?
  createdAt   DateTime @default(now())
  predictions ModelPrediction[]
}

model ModelPrediction {
  id             String       @id @default(cuid())
  taskId         String
  task           Task         @relation(fields: [taskId], references: [id])
  modelVersionId String
  modelVersion   ModelVersion @relation(fields: [modelVersionId], references: [id])
  data           Json         // same shape as Annotation.data for the workflow type
  createdAt      DateTime     @default(now())
}

model ClientProfile {
  id         String   @id @default(cuid())
  projectId  String   @unique
  project    Project  @relation(fields: [projectId], references: [id])
  attributes Json     // { formality, tone, voice, domain, ... }
}
```

### Enums

```prisma
enum WorkflowType {
  MT_PAIRS              // 1
  MQM_QE                // 2
  GEC_POST_EDIT         // 3
  CLIENT_VOICE          // 4
  AUDIO_DIARIZATION     // 5
  LANGUAGE_ID           // 6
  SPEAKER_ROLE          // 7
  TRANSCRIPTION         // 8
  NER                   // 9
  TRANSCRIPT_SUMMARY    // 10
}

enum TaskStatus {
  PENDING
  IN_PROGRESS
  COMPLETE
  SKIPPED
}
```

---

## Workflow Payload & Annotation Shapes

Each workflow has a typed `payload` (what the annotator sees) and `data` (what they produce).

### 1. MT Pairs (`MT_PAIRS`)

```ts
// Task payload
type MTPairsPayload = {
  sourceLanguage: string;     // BCP-47, e.g. "en"
  targetLanguage: string;     // e.g. "es"
  sourceText: string;
  referenceTranslation?: string;
}

// Annotation data
type MTPairsAnnotation = {
  rating: 'accept' | 'reject' | 'needs_edit';
  editedTarget?: string;
  comment?: string;
}
```

### 2. MQM Quality Estimation (`MQM_QE`)

```ts
type MQMPayload = {
  sourceLanguage: string;
  targetLanguage: string;
  sourceText: string;
  mtOutput: string;
}

type MQMError = {
  id: string;
  category: MQMCategory;      // see MQM 2.0 taxonomy below
  subcategory?: string;
  severity: 'critical' | 'major' | 'minor' | 'neutral';
  span: { start: number; end: number; side: 'source' | 'target' };
  comment?: string;
}

type MQMAnnotation = {
  errors: MQMError[];
  overallScore?: number;      // computed from errors
}
```

### 3. GEC Post-Editing (`GEC_POST_EDIT`)

```ts
type GECPayload = {
  sourceLanguage: string;
  targetLanguage: string;
  sourceText: string;
  qeOutput: string;           // MT output from the MQM task
  mqmErrors: MQMError[];      // carried forward from workflow 2
}

type GECAnnotation = {
  correctedText: string;      // full corrected segment
  corrections: Array<{
    errorId: string;          // references mqmErrors[].id
    originalSpan: { start: number; end: number };
    correctedText: string;
    correctionType: 'substitution' | 'deletion' | 'insertion';
  }>;
}
```

### 4. Client Voice/Tonal Edits (`CLIENT_VOICE`)

```ts
type ClientVoicePayload = {
  sourceText: string;
  mtOutput: string;
  qeOutput: string;
  apeOutput: string;          // GEC-corrected text
  clientProfile: {
    formality: 'formal' | 'neutral' | 'casual';
    tone: string[];           // e.g. ["empathetic", "authoritative"]
    domain: string;
    voiceGuidelines?: string;
    brandTerms?: string[];
  };
}

type ClientVoiceAnnotation = {
  editedText: string;
  changeLog: Array<{
    attribute: string;        // which profile attribute drove this edit
    original: string;
    revised: string;
  }>;
}
```

### 5. Audio Diarization (`AUDIO_DIARIZATION`)

```ts
type AudioDiarizationPayload = {
  audioUrl: string;
  durationSeconds: number;
}

type DiarizationSegment = {
  id: string;
  speakerLabel: string;       // "Speaker 1", "Speaker 2", etc.
  startTime: number;          // seconds
  endTime: number;
}

type AudioDiarizationAnnotation = {
  segments: DiarizationSegment[];
}
```

### 6. Language ID (`LANGUAGE_ID`)

```ts
type LanguageIDPayload = {
  audioUrl: string;
  durationSeconds: number;
  segments: DiarizationSegment[];   // from workflow 5
}

type LanguageIDAnnotation = {
  segments: Array<DiarizationSegment & { language: string }>;  // BCP-47
}
```

### 7. Speaker Role ID (`SPEAKER_ROLE`)

```ts
type SpeakerRolePayload = {
  audioUrl: string;
  segments: Array<DiarizationSegment & { language: string }>;
}

type SpeakerRoleAnnotation = {
  segments: Array<DiarizationSegment & {
    language: string;
    role: string;             // e.g. "agent", "customer", "narrator"
  }>;
}
```

### 8. Transcription (`TRANSCRIPTION`)

```ts
type TranscriptionPayload = {
  audioUrl: string;
  segment: DiarizationSegment & { language: string; role?: string };
}

type TranscriptionAnnotation = {
  transcript: string;
  confidence: 'high' | 'medium' | 'low';
  comment?: string;
}
```

### 9. NER (`NER`)

```ts
type NERPayload = {
  fullTranscript: string;
  language: string;
}

type NamedEntity = {
  id: string;
  type: NEREntityType;        // see enum below
  text: string;
  span: { start: number; end: number };
  evidenceSpans: Array<{ start: number; end: number }>;
}

type NERAnnotation = {
  entities: NamedEntity[];
}

type NEREntityType =
  | 'PERSON' | 'ORG' | 'LOCATION' | 'DATE' | 'TIME'
  | 'MONEY' | 'PRODUCT' | 'EVENT' | 'LAW' | 'LANGUAGE' | 'OTHER';
```

### 10. Transcript Summarization (`TRANSCRIPT_SUMMARY`)

```ts
type TranscriptSummaryPayload = {
  fullTranscript: string;
  segments: Array<DiarizationSegment & { language: string; role?: string; transcript?: string }>;
}

type Citation = {
  startTime: number;          // seconds
  endTime: number;
  speakerLabel?: string;
  quote: string;              // verbatim excerpt
}

type TranscriptSummaryAnnotation = {
  summary: string;
  keyPoints: Array<{
    point: string;
    citations: Citation[];
  }>;
}
```

---

## MQM 2.0 Taxonomy

Defined as a constant in `lib/mqm.ts`:

```ts
export const MQM_TAXONOMY = {
  Accuracy: {
    Addition: null,
    Mistranslation: null,
    Omission: null,
    Untranslated: null,
    "Do not translate": null,
  },
  Fluency: {
    "Character encoding": null,
    Grammar: null,
    Inconsistency: null,
    Punctuation: null,
    Register: null,
    Spelling: null,
    Typography: null,
  },
  "Locale Convention": {
    "Address format": null,
    "Currency format": null,
    "Date format": null,
    "Measurement format": null,
    "Number format": null,
    "Phone format": null,
    "Short forms": null,
    "Time format": null,
  },
  Terminology: {
    "Inconsistent use of terminology": null,
    "Wrong term": null,
  },
  Style: {
    Awkward: null,
    "Company Style": null,
    "Third-party Style": null,
    Unnatural: null,
  },
  "Non-translation": null,
  Other: null,
} as const;

export type MQMCategory = keyof typeof MQM_TAXONOMY;
```

---

## Model Prediction Tracking

The `ModelPrediction` table stores model outputs in the **same shape** as `Annotation.data` for the given workflow type. This enables direct comparison.

**Planned metrics (computed on the fly):**
- MT Pairs: % agreement on accept/reject
- MQM: Span overlap (IoU), category match rate, severity match rate
- GEC: ChrF/BLEU of corrected text vs human post-edit
- NER: Precision/Recall/F1 on entity spans and types
- Diarization: Diarization Error Rate (DER)
- Transcription: Word Error Rate (WER)
- Summary: ROUGE-L

---

## Build Order

Each phase is independently shippable.

| Phase | What | Workflows |
|---|---|---|
| **1** | Project scaffold: Next.js + Tailwind + shadcn + Prisma schema + nav | — |
| **2** | MT Pairs annotation UI + project/task CRUD + basic dashboard | 1 |
| **3** | MQM span annotator (text highlighting + error taxonomy picker) | 2 |
| **4** | GEC post-editor (diff view + correction tracking) | 3 |
| **5** | Client Voice editor (before/after + profile panel) | 4 |
| **6** | Audio player infrastructure + Diarization UI | 5 |
| **7** | Language ID + Speaker Role labelers | 6, 7 |
| **8** | Transcription + NER annotators | 8, 9 |
| **9** | Transcript Summarization | 10 |
| **10** | Model version CRUD + prediction upload + comparison views | — |

---

## Development

```bash
npm install
npx prisma generate
npx prisma db push
npm run dev
```

App runs at http://localhost:3000.

To seed with sample data:
```bash
npx tsx prisma/seed.ts
```
