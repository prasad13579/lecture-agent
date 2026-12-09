# Designed for student affordability

[Back to README](../README.md) · [Competitive landscape](COMPETITIVE_LANDSCAPE.md)

The design goal is to avoid a mandatory Lecture Agent subscription while reducing dependence on paid inference. This is distinct from a guarantee that every third-party model invocation is free.

| Mechanism | Cost implication | Limit |
|---|---|---|
| Local Phonon-2 ASR | No cloud transcription request when local inference succeeds | CPU time, energy and provisioned model assets; cloud fallback can incur fees |
| Background segment checkpoints | Reuse completed transcription work | Missing/corrupt artifacts may need reprocessing |
| Model-specific note checkpoints | Avoid repeating compatible completed note sections | Different contracts can require new generation |
| Task-aware routing | Rank eligible models by configured efficiency | Scores are not live prices; approved alternatives may be unavailable |
| Staged core and optional work | Publish required products first | Screenshot quota bypass and fixed-model diagram route remain |
| Local visual filtering | Reduce candidates sent to vision | Savings depend on actual payload and provider pricing |
| Bring your own key | No mandatory separate routing gateway plan | Users are responsible for provider terms, free allowances and billing settings |
| Live subtitles disabled on active path | Preserve cloud ASR quota for durable transcript | No live subtitles claim |

Current code includes a confirmed-entitlement free-only candidate filter, but normal routing does not enforce it. Note-provider resource state may be reinitialized between stages; universal quota protection is not verified. The proper claim is **cost-conscious design and intended free application access**, not unlimited, guaranteed zero-cost AI.

R9 is free to use and requires no Lecture Agent account, email confirmation or trial. Older pilot screenshots may show historical trial labels. The provider accounts you connect have their own quotas, eligibility and billing settings. See the [installation and API key guide](INSTALLATION.md).
