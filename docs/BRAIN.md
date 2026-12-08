# Brain: task-aware model orchestration

[Back to README](../README.md) · [Qualification](MODEL_QUALIFICATION.md) · [Comparison](COMPETITIVE_LANDSCAPE.md)

Brain is a deterministic policy and execution layer, not a new foundation model or a general autonomous agent. It chooses approved candidates for known workflow tasks and delegates to appropriate inference adapters.

## Decision contract

| Input | Meaning |
|---|---|
| Task and execution profile | ASR, Detailed Notes, merge, omission audit, revision or Q&A |
| Capability | The model supports the required modality and operation |
| Approval and quality floor | A task-specific evidence record must meet the configured minimum |
| Provider availability | Conclusive negatives can exclude candidates; incomplete discovery is not a conclusive negative |
| Resources | Configured provider state and task priority |
| Efficiency | Configured relative score, not measured real-time prices |

The conceptual selection algorithm (pseudocode, not application source):

```text
eligible = candidates approved for the task and execution profile
eligible = filter by capability, quality floor and usable provider
eligible = remove candidates conclusively unavailable
eligible = apply applicable resource protection
for candidate in descending configured efficiency:
    execute using the candidate's adapter
    on success: return result
    on classified recoverable provider failure: continue
    on hard application/content failure: stop
if no eligible candidate remains: fail or defer
```

Availability discovery and model qualification are separate: an API catalog showing a model does not grant approval. Background refresh, cached observations and a pinned approval context help the parent and backend agree on eligible models.

## Example routes

| Task | Implemented routes (eligibility varies) |
|---|---|
| Transcription | Phonon-2 native CPU subprocess, Groq Whisper, Deepgram Nova-3 |
| Detailed Notes | Google Gemini, Cloudflare Gemma, Groq chat/structured GPT-OSS profiles |
| Merge | Approved text adapters; local chronological join on failure |
| Revision and omission audit | Distinct approved execution profiles; recovery or deferral |
| Q&A | Task-approved text adapter; practice retrieval is a separate lookup |

A synthetic test selected local Phonon for ASR and the same Gemini model for two different note tasks. This demonstrates task separation, not a claim that these models are universally best or available today. Fallback requires another eligible model; revision may have just one and can be deferred.

## Durable recovery

Transcript checkpoints are stored by audio segment. Detailed-note checkpoints bind the source transcript, section plan, model, language, prompt/schema contract and output hashes. A failed primary attempt may be resumed, but outputs from incompatible contracts are not mixed. Detailed Notes publish before derivative products. Repeated Finish in the controlled source and bytecode run made zero additional mocked note requests.

## Verification and limits

- Core task selection, eligibility, ranking, registry enforcement, classified fallback, discovery, local adapter routing, note routing and checkpoint recovery passed scoped tests.
- The R7 candidate was tested using extracted first-party bytecode with development dependencies and mocked provider and authentication boundaries. This was not a fresh installed or live-provider run.
- ASR quota handling has focused coverage. Notes do not yet maintain a proven cross-stage provider quota budget; normal routing does not enforce confirmed-free entitlement.
- Screenshot selection can bypass quota policy; generated diagrams use a separate fixed-model path after an action gate. These optional visual stages are not fully orchestrated.
- Wider regression failures remain (see [Benchmarks](BENCHMARKS.md)).

## Implementation evidence index

Source references are identifiers from the private development audit, provided for traceability; the proprietary files are not published here.

| Source module | Relevant symbols / audited lines |
|---|---|
| agent_brain.py | Task, Model, TaskEvidence (15); effective_model_registry (482); get_candidates (532); rank_candidates (571); execute_with_fallback (650); coordinate_lecture (728) |
| lecture_transcriber.py | transcribe_lecture (762); ASR exhaustion handling (844) |
| final_notes_generator.py | _request_detailed_part (400); detailed_checkpoint_contract (642); prepare_checkpoints (657); generate_final_notes (828); generate_note_products (1004) |
| provider_availability_service.py | ProviderAvailabilityService.start (86) |
| approved_registry_session.py | initialize (136); child_environment (179) |

Evidence: December 2026 private source audit and Brain functional verification (current working tree and R7 candidate).
