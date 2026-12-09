# System architecture

[Back to README](../README.md)

Lecture Agent is a native Windows desktop application with separate processing and PDF workers. The architecture avoids putting long inference and native PDF work directly on the main Tk event loop.

```mermaid
flowchart TD
    U["Tk desktop UI"] --> A["AI setup and Windows Credential Manager"]
    U --> B["Lecture backend subprocess"]
    B --> R["Brain"]
    R --> L["Local ASR"]
    R --> C["Cloud adapters"]
    B --> S["Local session artifacts"]
    S --> U
    U --> Q["Study Companion and Ask AI"]
    Q --> R
    U --> P["PDF worker"]
    P --> U
    U --> E["ReportLab export"]
```

## Responsibilities

| Component | Responsibility |
|---|---|
| Desktop UI | Lecture controls, local library, note products, captures, annotations, subject continuity and study Q&A |
| Backend subprocess | Capture lifecycle, session state, transcription, note products, optional visuals and recovery |
| Brain | Task-specific approvals, capability filters, ranking, applicable resource policies and fallback |
| Provider adapters | Model-specific request construction, validation and error classification |
| Local library | Session metadata, transcripts, notes, imported documents, capture artifacts and separate annotation records |
| PDF worker | Inspect imported PDFs and render bounded page bitmaps with text geometry |
| AI setup | Optional provider credential configuration for cloud tasks. The local library opens without a Lecture Agent account or provider key. |

The UI consumes backend events using a reader thread and Tk polling. Metadata replacements are atomic. A local unfinished session can be discovered and retried. The frozen Windows application places user data outside the replaceable program directory.

## Lifecycle

1. Start a session with subject, title and output-language settings.
2. Capture default playback audio into durable PCM/WAV segments while background ASR runs on closed segments.
3. On Finish, drain work, reuse segment checkpoints, assemble and verify the transcript.
4. Generate the Detailed Notes product, then derive Revision Notes and process eligible optional visuals.
5. Return artifacts to the study library. Existing products remain available when an optional derivative fails.

## Reader and export

PDFium handles imported PDF inspection and page rendering in a separate process. Continuous scrolling loads a bounded neighborhood of pages and preserves geometry for text selection and highlight overlays. Stored annotations attach to page identity/coordinates or lecture text offsets. ReportLab creates notes PDFs with supported formatting and Devanagari shaping. Imported PDF reading requires a readable text layer; OCR is not implemented.

## Stack and distribution

Python 3.13 development runtime, Tk/Tcl and CustomTkinter; SoundCard and NumPy; native Phonon-2; Google/Groq/Cloudflare/Deepgram adapters; pypdfium2, ReportLab, HarfBuzz and Pillow; Windows credential APIs and independent Ed25519 registry trust. PyInstaller and Inno Setup form the controlled Windows x64 build workflow. Exact dependency declarations are not a hash-locked reproducible build claim. R9 remains account-free and unsigned. R9 passed automated fresh-install and upgrade acceptance, followed by manual acceptance on Laptop 2. R8 was the preceding tested candidate. Its Windows 11 x64 candidate passed manual fresh-install and upgrade acceptance.

## Audited reference points

- lecture_agent_ui.py: run_backend (186), launch_backend (3342), render_notes (3877), polling (4471)
- lecture_runtime.py: data_directory (11), dispatch (24)
- lecture_session.py: record_segment (255), transcript verification (488), _process_session (594)
- lecture_pdf_worker.py: main (7), lecture_pdf_continuous.py: update_visible (133)
- lecture_pdf_export.py: export_notes_pdf (119)
- lecture_continuity.py: save_summary (79), lecture_companion.py: study_history (32)

These references identify private source reviewed in the technical audit, not files in this public showcase.
