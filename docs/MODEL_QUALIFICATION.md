# Model qualification and registry trust

[Back to README](../README.md) · [Brain](BRAIN.md)

Brain separates three facts: whether a provider advertises a model, whether that model is approved for a particular task, and whether the request succeeds at runtime. These should not be treated as equivalent.

## Qualification pipeline

```mermaid
flowchart TD
    C["Freeze task-specific evaluation cases"] --> M["Run candidate model/profile"]
    M --> J["Evaluate output and control cases"]
    J --> V["Classify and aggregate verdicts"]
    V --> A{"Admission review"}
    A -->|Approved sealed result| R["Task-specific registry entry"]
    A -->|Rejected or insufficient evidence| N["No approval"]
    R --> S["Authenticated distribution"]
    S --> P["Pin approved context at session startup"]
    P --> B["Brain eligible candidates"]
```

The development qualification tools freeze cases, collect evidence, classify verdicts and seal results for controlled admission. The normal student app uses admitted task/profile evidence; new names from catalog discovery are not automatically promoted. The registry has an Ed25519 signature-verification path, rollback protection and a last-good cache. A newly downloaded snapshot can be activated separately from the in-progress session.

## Historical experiments

- Frozen A/B/C note tests are recorded in Project Knowledge. They are model-version and fixture-specific, not evidence for every lecture.
- A local M-Prometheus judge produced a false pass on a deliberately corrupted routing control. It was rejected for that use.
- A MiniCheck/Flan-T5-Large experiment recorded scores of 0.0358 and 0.9219 on negative and positive routing controls. Those controls did not establish completeness-audit accuracy.
- Jev shadow risk measurements exposed the danger of treating a low score as proof of no omissions. It remains observational and has no authority over the student-visible notebook.

The important engineering decision is not that any particular judge always works, but that availability, qualification, approval and runtime selection remain distinct.

## Scope and sources

Offline tests verified signature acceptance and rejection, rollback behavior, last-good preservation, session inheritance and task isolation using disposable keys. Fresh live registry service behavior is not claimed. Quality floors and efficiency scores are configured evidence, not continuous measurements of live model quality.

Private audit references: qualification/semantic_decision.py classify (30), build_request (57), aggregate_case_verdicts (145); qualification/approval_registry.py admit_sealed_result (96); approved_registry_distribution.py Ed25519RegistryVerifier (46); approved_registry_session.py initialize (136); agent_brain.py get_candidates (532).
