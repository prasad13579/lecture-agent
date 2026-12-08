# Competitive landscape: where Brain fits

[Back to README](../README.md) · [Cost efficiency](COST_EFFICIENCY.md)

Research snapshot: 8 December 2026. This comparison uses public vendor/project documentation, not independent performance tests. Features and pricing can change by plan, account and region. Similar technologies exist; we do not claim Brain invented model routing or is the only free option.

## Model routers and AI gateways

| Technology | Documented focus and overlap | Pricing / deployment distinction |
|---|---|---|
| **Brain** | Embedded task-specific approval, quality floor, configured efficiency ranking, availability, classified fallback and lecture processing checkpoints; native ASR plus cloud text inference | Integrated into Lecture Agent; intended free app access, keys and inference costs separate |
| [LiteLLM](https://docs.litellm.ai/docs/) | General provider interface, self-hosted gateway, routing, retries, fallbacks and spending visibility | Open-source library; hosting and provider charges may apply |
| [OpenRouter](https://openrouter.ai/pricing) | Hosted model access and routing; broad provider ecosystem and preference policies | Published Free plan offers selected free models; pricing table lists auto-routing/preferred vendor selection on paid tiers, not Free. Selected-model inference pricing applies |
| [RouteLLM](https://github.com/lm-sys/RouteLLM) | Research framework for learning when a prompt needs a stronger model; configurable cost-quality threshold | Apache-2.0 framework, self-hostable; provider/compute costs separate |
| [vLLM Semantic Router](https://github.com/vllm-project/semantic-router) | Programmable semantic and policy decisions across local, private and cloud backends; model selection/combination, evaluation and tools | Apache-2.0; compute and upstream model charges separate |
| [Portkey](https://portkey.ai/pricing) | Gateway, provider abstraction, fallback, retries, routing, observability and prompt management | Open-source self-hosted option and free hosted tier; published Production plan USD 49/month at research time, plus applicable inference costs |

Brain is narrower than these general-purpose systems. It is not intended as a public universal model gateway or multi-tenant enterprise API. Other technologies can support custom policies, local inference or workflow integration. The distinction is Brain's **specific integration with a lecture lifecycle and task-level approval evidence**, not exclusive ownership of any individual capability.

RouteLLM's reported cost/quality benchmarks and the other projects' published results use different workloads; they cannot be compared numerically with our speech or PDF fixture results.

[LangGraph](https://langchain-ai.github.io/langgraph/concepts/persistence/) is an open-source workflow framework with checkpointed graph state, continuity and recovery; model inference and hosted infrastructure are separate costs. Agent frameworks solve a related but different problem: durable workflow state, tool execution and application coordination can be provided by general frameworks, whereas Brain's role is principally model selection and fallback inside the already-defined lecture workflow. No claim is made that a framework could not implement the same policy.

## Student-facing alternatives

| Product | Publicly documented scope | Published access model |
|---|---|---|
| **Lecture Agent** | System audio, hybrid ASR, detailed reconstruction, revision, local study reader and AI questions | Free application access is the intended policy; current pilot builds may show trial/access gates; provider costs separate |
| [Otter](https://otter.ai/pricing) | Meeting/recording transcription, summaries and AI chat | Free Basic plan lists 300 monthly transcription minutes; paid plans offer higher limits |
| [Coconote](https://coconote.app/) | Lecture/document notes, study materials, quizzes, flashcards and chat | Free to get started; provider's [upgrade offer](https://coconote.app/upgrade) lists three-day trial then USD 119/year for unlimited materials |
| [StudyFetch](https://www.studyfetch.com/tools) | AI study tools for documents, lecture video, quizzes, flashcards and other learning materials | Free to try; paid plans unlock more generations and longer files; exact price not established here |
| [Google NotebookLM / Gemini Notebook](https://support.google.com/gemininotebook/answer/16213268?hl=en-IN) | Source-grounded study and notebook chat, reports, audio/video overviews and other artifacts | Free standard access with quotas and paid upgrades for higher limits |

All listed learning products have free entry points or trials; it would be incorrect to say all of them are paid-only. Their official feature lists do not establish their entire internal architectures, so absent details about routing are not evidence that they lack routing.

## What is meaningful about the design

- Qualification for a named educational task before routing, rather than merely treating an available model as eligible.
- Local CPU ASR integrated into a recoverable lecture workflow.
- High-fidelity reconstruction, omission-only audit and separate revision contracts.
- A local annotation-aware study library rather than only an API response.
- No mandatory subscription to an external model-routing gateway.

## Source notes

Official references linked in the tables, plus [OpenRouter Auto Router](https://openrouter.ai/openrouter/auto/providers) (selected model billing) and [vLLM router architecture](https://github.com/vllm-project/semantic-router/blob/main/website/docs/overview/semantic-router-overview.md). Pricing details reflect inspected documentation, not checkout quotes or a promise of future eligibility. Lecture Agent claims draw on the private technical audit and Brain functional verification. No head-to-head cost, output-quality or reliability evaluation has been performed.
