<div align="center">

# Lecture Agent

### A lecture-to-knowledge system, powered by task-aware AI orchestration.

**Capture the lecture. Preserve the reasoning. Learn at your own pace.**

![Platform](https://img.shields.io/badge/Platform-Windows%2011-2563eb)
![Python](https://img.shields.io/badge/Built%20with-Python-3776AB)
![Inference](https://img.shields.io/badge/Inference-Local%20%2B%20Cloud-0d9488)
![Access](https://img.shields.io/badge/Access-Free%20%26%20account--free-15803d)
![Version](https://img.shields.io/badge/Version-v0.1.4%20R9-64748b)

[![Download for Windows 11 x64](https://img.shields.io/badge/Download-Windows%2011%20x64-2563eb?style=for-the-badge)](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/LectureAgent-0.1.4-R9-Windows11-x64-Setup.exe)

[Installation and API key setup](docs/INSTALLATION.md)

[Product demo](#product-demo) · [Brain](#brain--the-orchestration-engine) · [Architecture](#system-architecture) · [Engineering evidence](#engineering-evidence) · [Availability](#availability)

</div>

Lecture Agent is a Windows desktop application built to help students turn lectures into **detailed learning notes, rapid-revision material and a personal study library**. It is designed around a simple problem: a short summary may preserve a lecture's conclusions while losing the reasoning that made them understandable.

Unlike a single-prompt summarizer, Lecture Agent combines system audio capture, recoverable transcription, a task-aware model orchestrator named **Brain**, multiple note-generation stages and a local study environment.

Lecture Agent is free to use and requires no Lecture Agent account. The Windows installer includes offline Phonon-2 transcription. Gemini is required for the complete notes workflow. Groq and Cloudflare are optional backups. AI features use your own provider credentials. Provider quotas, fees and eligibility apply separately.

## Product demo

![Detailed learning notes in Lecture Agent](assets/learn-notes.webp)

*Actual desktop application screenshot, cropped to exclude an external slide. Screenshots were captured during an earlier pilot. Any visible trial label belongs to that build. R9 has no registration, login, or trial.*

| Learn and revise | Study in your preferred language |
| --- | --- |
| ![Revision notes](assets/revision-notes.webp) | ![Marathi learning notes](assets/marathi-notes.webp) |
| Compact revision material derived from Detailed Notes. | English, Hindi and Marathi note-generation options. |

| Ask questions about your lecture | Continue learning across your library |
| --- | --- |
| ![Lecture-specific Ask AI](assets/ask-ai.webp) | ![Study Companion conversation](assets/study-companion.webp) |
| Lecture-grounded explanations or optional expanded explanations. | Contextual study conversations using saved lecture material. |

<details>
<summary>See the recording and processing workflow</summary>

| Start a lecture | Capture system audio | Process notes |
| --- | --- | --- |
| ![Start lecture and previous-session recap](assets/lecture-continuity.webp) | ![Live recording](assets/live-recording.webp) | ![Preparing notes](assets/processing.webp) |

</details>

## What Lecture Agent does

- **Capture and transcribe:** Windows playback audio, background transcription of completed segments, local CPU ASR when available and eligible cloud alternatives.
- **Reconstruct teaching:** Detailed Notes preserve explanations, derivations, caveats and useful examples rather than simply shortening everything.
- **Revise:** A separate prompt derives compact Revision Notes from the completed detailed product.
- **Study actively:** Subject continuity, contextual Ask AI and Study Companion.
- **Work with documents:** Local TXT/PDF import, native PDF reading, highlights, sticky notes and notes-to-PDF export.
- **Include visuals:** Optional screenshot selection and structured educational diagrams, with output validation and partial-failure handling.

## Brain — the orchestration engine

Brain is a custom, embedded model selection and recovery layer for educational AI tasks. Model eligibility is established separately for each task; being available through a provider is not sufficient to become approved.

```mermaid
flowchart TD
    T["Task and execution profile"] --> E["Approval, capability and quality checks"]
    E --> A["Provider availability and resource policies"]
    A --> R["Rank eligible models by configured efficiency"]
    R --> X["Execute local or cloud adapter"]
    X --> S{"Successful?"}
    S -->|Yes| P["Return and checkpoint output"]
    S -->|Classified retryable failure| F["Next eligible candidate"]
    F --> X
    S -->|Hard failure or no candidate| D["Stop or defer safely"]
```

Brain's core transcription and note-generation routing was exercised offline against current source and extracted R7 candidate bytecode. Tests cover approval, availability, fallback and checkpoint contracts. This is not a claim that every AI request is orchestrated or that live inference always succeeds.

**Read:** [Brain architecture](docs/BRAIN.md) · [Model qualification](docs/MODEL_QUALIFICATION.md) · [Comparison with existing routers](docs/COMPETITIVE_LANDSCAPE.md)

## System architecture

```mermaid
flowchart TD
    UI["Windows desktop UI"] --> B["Lecture backend worker"]
    UI --> Keys["Windows Credential Manager for provider keys"]
    B --> Audio["System audio and segment writer"]
    Audio --> Brain["Brain task router"]
    Brain --> ASR["Local Phonon or cloud ASR"]
    ASR --> TX["Verified transcript"]
    TX --> Notes["Brain-routed note generation"]
    Notes --> Detail["Detailed Notes"]
    Detail --> Rev["Revision Notes"]
    Detail --> Store["Local study library"]
    Rev --> Store
    B --> Visual["Optional visual processing"]
    Visual --> Store
    UI --> Store
    UI --> PDF["PDFium worker and PDF export"]
```

[Architecture and lifecycle](docs/ARCHITECTURE.md) · [Audio pipeline](docs/AUDIO_PIPELINE.md)

## Prompt engineering: learning is not summarization

The note pipeline reconstructs sections, merges them with retention of substantive details, optionally audits the merged document for omissions, and derives a revision product. Outputs are grounded in provided lecture evidence, with task-specific contracts.

```mermaid
flowchart TD
    TR["Verified transcript"] --> C["Balanced sections"]
    C --> D["Detailed reconstruction"]
    D --> M["Merge or chronological join"]
    M --> O["Optional omission-only audit"]
    O --> N["Publish Detailed Notes"]
    N --> R["Generate Revision Notes"]
```

One instruction from the actual reconstruction prompt:

> Length follows substantive teaching, never a page count.

See [actual prompt excerpts, payload shapes and output contracts](docs/PROMPT_ENGINEERING.md).

## Engineering evidence

| Measurement | Recorded result | Scope |
| --- | ---: | --- |
| Fresh focused technical audit | **48 distinct tests passed** | Two offline/native runs with overlapping tests |
| Brain verification categories | **9 pass / 2 partial / 1 fail** | Controlled offline verification; not live provider acceptance |
| Local ASR comparison | **2.43× faster** | Historical 76.025-minute fixture: Phonon-2 vs Whisper-small |
| Visual filtering | **94.9% fewer candidates** | One historical 138-frame fixture reduced to seven |
| Long PDF rendering | **3 resident pages; 24.7 MiB** | One-machine scoped test, accounted page data only |

These measurements are fixture-specific, not guarantees or head-to-head comparisons with other products. A wider Brain regression run had outstanding failures; see [benchmarks and test scope](docs/BENCHMARKS.md).

## Designed for affordability

A local ASR route avoids cloud transcription requests when it succeeds. Reusable checkpoints limit repeated inference; visual filtering reduces image candidates; provider routing avoids mandatory reliance on a separately subscribed model gateway. The app is free to use. Cloud AI providers may impose quotas, require keys or charge for eligible paid routes. **The present implementation does not guarantee zero-cost cloud inference.**

[Cost design and comparisons](docs/COST_EFFICIENCY.md) · [Competitive landscape](docs/COMPETITIVE_LANDSCAPE.md)

## Technology stack

| Layer | Technologies |
| --- | --- |
| Desktop | Python, Tk/Tcl, CustomTkinter |
| Audio | Windows WASAPI, SoundCard, NumPy, PCM/WAV |
| Speech recognition | Phonon-2 CPU runtime, Groq Whisper, Deepgram |
| Text inference | Google Gemini, Cloudflare Workers AI, Groq |
| PDF and rendering | PDFium (pypdfium2), ReportLab, Pillow, HarfBuzz |
| Credentials and trust | Windows Credential Manager, Ed25519 registry authentication |
| Distribution | PyInstaller, Inno Setup |

## Engineering documentation

| Document | Contents |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Process boundaries, storage, lifecycle and stack |
| [Brain](docs/BRAIN.md) | Candidate selection, resource policy, fallback and limitations |
| [Prompt engineering](docs/PROMPT_ENGINEERING.md) | Actual excerpts, sectioning and output contracts |
| [Model qualification](docs/MODEL_QUALIFICATION.md) | Evaluation, approval and registry trust |
| [Audio pipeline](docs/AUDIO_PIPELINE.md) | Capture, segments, transcription and recovery |
| [Visual intelligence](docs/VISUAL_INTELLIGENCE.md) | Screenshots, deduplication and typed diagrams |
| [Benchmarks](docs/BENCHMARKS.md) | Measurements, test scope and unresolved evidence |
| [Engineering decisions](docs/ENGINEERING_DECISIONS.md) | Trade-offs, rejected approaches and reader engineering |
| [Security and privacy](docs/SECURITY_AND_PRIVACY.md) | Data boundaries and credential handling |
| [Competitive landscape](docs/COMPETITIVE_LANDSCAPE.md) | Existing routers, frameworks and learning products |
| [Cost efficiency](docs/COST_EFFICIENCY.md) | Free application access, provider costs and cost controls |

## Availability

**Platform:** Windows 11 x64. Version 0.1.4 R9 passed automated fresh-install and upgrade tests, followed by manual acceptance on a second Windows laptop. The v0.1.4 download link becomes available when the release is published and the showcase is accessible to the reader.

**Release materials:** [Third-party compliance archive](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/LectureAgent-R9-ThirdParty-Compliance-Support.zip) and [Third-party notices](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/Release-Third-Party-Notices.txt).

**Unsigned installer:** Windows may report an unknown publisher, and managed devices may block installation. Verify the [release checksum](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/SHA256.txt) and follow your device administrator?s policy.

This repository contains product and engineering documentation. The desktop application source is private. See [Third-party notices](docs/THIRD_PARTY_NOTICES.md).

## Feedback

Interested in the project? Star the repository and share feedback through [GitHub Issues](https://github.com/prasad13579/lecture-agent/issues). Please do not post lecture contents, API keys or personal account details in issues.

**Built for learners. Engineered to preserve knowledge.**
