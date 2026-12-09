# Engineering measurements and verification

[Back to README](../README.md)

The following results come from project records and December 2026 audit runs. They are not independent certifications or universal performance guarantees.

## Local speech recognition — historical fixture

| Metric | Phonon-2 | Whisper-small |
|---|---:|---:|
| Audio duration | 76.025 min | 76.025 min |
| Recorded processing time | 415.284 s | 1009.837 s |
| Approximate real-time factor (speed relative to playback) | 10.98× | 4.52× |

On this cached fixture Phonon-2 was about **2.43× faster**. No general accuracy superiority is inferred. Hardware, caching, speech content and model configuration affect results. The audit did not rerun native ASR.

## Visual selection — historical fixture

| Stage | Candidates |
|---|---:|
| Input | 138 |
| Earlier filtering | 17 |
| Episode compaction | 7 |

The reduction from 138 to seven is 94.9%. Candidate reduction is not equivalent to measured token-cost savings or semantic recall improvement. Different footage can require more candidates.

## Native reader — fresh audit fixture

| Measure | Recorded result |
|---|---:|
| First render | 3.40 s |
| Slowest measured page neighborhood | 1.75 s |
| Maximum measured Tk update | 46.6 ms |
| Resident pages reported | 3 |
| Accounted page data | 24.7 MiB |

These are one-machine long-PDF fixture measurements; page data does not mean total process RAM. Source supports a six-page resident cap and 48 MiB accounted cache budget.

## Automated testing

The technical audit ran 44 focused headless tests and 11 native Windows tests, seven overlapping, for **48 distinct passing tests**. The source contained 175 top-level test files, not 175 passing test suites.

Brain verification:

| Category | Verdict |
|---|---|
| Task selection | Pass |
| Capability and quality policy | Pass |
| Efficiency ranking | Pass |
| Approved registry enforcement | Pass within Brain |
| Provider fallback | Pass for classified errors |
| Rate limits and exhausted quotas | Partial |
| Provider discovery | Pass offline; live untested |
| Local Phonon route | Pass adapter/routing; native untested |
| Detailed and revision routes | Pass core routing |
| Checkpoint recovery | Pass focused contracts |
| Optional quota protection | Partial |
| Complete inference-path coverage | Fail |

The broad run executed 382 tests and reported 14 failing assertions/subtests across 12 methods, zero errors and zero skips. Some fixtures appear to encode older UI or prompt expectations; others concern note generation or availability and remain unresolved. A separate corrected discovery/cache run passed 48/48.

## Release evidence

Historical R7 first-party bytecode was exercised with mocked inference and authentication. R8 subsequently passed 204 focused offline and six native checks. Local R8 verification included packaged offline Phonon speech, PDF import/render, and fresh install and synthetic upgrade file integrity. Manual Laptop 2 acceptance confirmed a fresh standard-user install and an existing-user upgrade, Gemini setup, recording, Learn Notes, Revision Notes, Study Companion, PDF export and persistence. These are scoped results.

## Evidence index

Private project records: TESTS_AND_EVIDENCE.md (historical ASR, visual and qualification records); test_pdf_continuous.py (long-document fixture, line 172); test_agent_brain.py; test_asr_rate_limits.py; test_note_checkpoint_fallback.py; December 2026 technical audit and Brain functional verification. Raw private reports and personal lecture data are not distributed.

R9 subsequently passed 204 offline regression tests, 6 native tests and 34 packaging tests. Installed acceptance included offline Phonon transcription, PDF rendering, fresh installation and R8-to-R9 upgrade. Manual acceptance on Laptop 2 also passed. These are scoped results, not a universal compatibility guarantee.
