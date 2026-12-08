# Visual processing and educational diagrams

[Back to README](../README.md)

The optional visual pipeline combines an independent local lecture-window sampler, local filtering and cloud vision selection. It aims to retain useful teaching visuals while avoiding sending every sampled frame to inference.

```mermaid
flowchart TD
    F["Sampled lecture frames"] --> L["Local episode and similarity filter"]
    L --> B["Bounded image batches"]
    B --> S["Semantic selection"]
    S --> C["Optional global consolidation"]
    C --> P["Selected captures and gallery"]
    N["Lecture evidence and selected capture context"] --> D["Typed diagram planner"]
    D --> V["Schema and anchor validation"]
    V --> R["Deterministic diagram rendering"]
```

Vision batches contain at most eight images and bounded note/transcript excerpts. Candidate indices are validated. Successful batches can survive failures; invalid global consolidation preserves prior selections. The generated diagram planner receives permitted anchors and existing capture context, returns structured specifications, and validates types and size before rendering. It is not unrestricted image generation.

## Engineering trade-offs

- A historical 235-frame fixture was reduced to eight candidates, but overly aggressive deduplication missed important diagrams.
- Forcing frequent coverage increased candidate count to 47; this was judged expensive and noisy on that fixture.
- On another fixture, episode compaction reduced 138 frames to seven rather than 17. Selecting the latest frame blindly was rejected because an earlier frame can be more complete.
- Large contact sheets lost legibility; broad temporal consolidation risks merging separate concepts.

## Scope

Screenshot selection can still bypass Brain quota protection. Diagram execution uses its own fixed-model route after Brain decides whether it may run. Neither path should be advertised as universally routed by Brain or guaranteed free. Optional visual inference can send captures and context to cloud providers.

Private audit references: capture_visual.py AutomaticVisualSampler (243); visual_frame_filter.py _best_completed_index (118), filter_visual_samples (223); visual_semantic_selector.py _gemini_select (148), _final_visual_consolidation (408), select_visuals (514); lecture_visual_planner.py planning_input (161), ensure_visual_plan (281).
