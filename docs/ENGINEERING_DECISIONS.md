# Engineering decisions and lessons

[Back to README](../README.md)

| Challenge | Approach chosen | Why / residual limit |
|---|---|---|
| Long capture competes with ASR | Separate writer and ASR responsibilities; five-minute segment rotation | Recording can continue while closed audio transcribes; Finish can still wait on outstanding work |
| Nonempty output can be incomplete | Verify ordered transcript assembly before audio cleanup | Preserve recoverable artifacts if verification fails |
| Whisper boundary duplication | 30-second request windows with three-second overlap and deduplication | Previous-text conditioning was rejected after hallucination in historical testing |
| Aggressive summarization loses teaching | Section reconstruction, merge, omission-only audit, separate revision | Preserve pedagogy; fidelity remains dependent on model outputs |
| Model availability changes | Separate catalog observations from signed task approvals | Availability does not establish suitability |
| Interrupted inference | Model-specific hashed checkpoints | Resume compatible sections without mixing model contracts |
| Vision can over-prune evolving diagrams | Local episode compaction plus bounded semantic batches | Avoid blind last-frame selection and overly broad deduplication |
| Large PDFs consume resources | Dedicated PDFium worker, virtualized page neighborhood and bounded cache | Reduce resident page data; no OCR path |
| Annotations drift after layout changes | Source positions and page-space geometry sidecars | Retain identity through rendering transformations |
| Multilingual native reader limitations | Direct output-language generation and Devanagari shaping work | Native Tk still has known mixed-script interaction limits |
| Packaging must preserve user data | Staged source allowlist, native resource checks, separate per-user data directory | Controlled candidate checks do not substitute for signed reproducible public release |

## Experiments not shipped as production features

Chromium/WebView2 reader experiments explored text geometry and interaction alternatives. The current reader remains Tk. Some floating annotation and callout-border designs were dropped after interaction/safety concerns. Local judge experiments uncovered false passes; Jev shadow measurements remain research rather than controlling omission auditing.

The engineering principle is to retain a simple, testable output contract, recover from failures without losing completed work, and distinguish a successful experiment from a shipped feature.
