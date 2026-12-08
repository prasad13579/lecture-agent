# Security and privacy boundaries

[Back to README](../README.md)

Lecture Agent is local-first for eligible transcription and local study operations, not fully offline or end-to-end encrypted by default.

| Operation | Data boundary |
|---|---|
| Local transcription | Audio processed by provisioned local runtime when successful |
| Cloud transcription | Audio sent to the configured eligible provider |
| Detailed Notes / revision | Transcript sections or notes sent to text provider |
| Ask AI / Study Companion | Relevant notes, question and eligible conversation context sent to provider |
| Optional visuals | Selected images and contextual lecture text sent to vision provider |
| Application access | R8 opens without a Lecture Agent account, email confirmation, trial or entitlement check |
| Local library | Ordinary per-user application files, including study material and sidecar annotations |

The frozen client stores provider keys in Windows Credential Manager. Model registry updates are authenticated with Ed25519 signatures; admission, availability and session pinning remain separate. Registry authentication does not authenticate the truth of inference output.

Saved study material can be opened without internet or provider credentials. Cloud inference requires connectivity and usable provider credentials. Cloud fallback can leave the device, so local-first is not an offline-only assurance. A PDF subprocess improves fault isolation but is not a privilege sandbox.

Only record lectures and publish captures when authorized. Do not submit private lectures, credentials or personal information in GitHub issues. Provider terms and privacy practices apply to submitted content. This is a design overview, not a penetration test, compliance certification or claim of verified current server security.
