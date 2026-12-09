# Install Lecture Agent on Windows 11

[Back to README](../README.md)

Lecture Agent is free to use. You can open saved material without creating a Lecture Agent account. Cloud AI features use your own provider credentials.

1. Download the [Windows 11 x64 installer](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/LectureAgent-0.1.4-R9-Windows11-x64-Setup.exe). The link becomes available after publication and requires access to the showcase while the repository is private.
2. Compare the file?s SHA-256 with [SHA256.txt](https://github.com/prasad13579/lecture-agent/releases/download/v0.1.4/SHA256.txt). In PowerShell, run:

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\LectureAgent-0.1.4-R9-Windows11-x64-Setup.exe"
~~~

Expected SHA-256: `8af63d0d18a8d31329436376bb0c73cd78e8ae49b93c773450a9375ec5b2e929`.

3. Run Setup and open **Lecture Agent** from the Start menu. The installer is unsigned. Windows may show an unknown-publisher warning or block it on a managed device. Verify the download source and checksum and follow your administrator?s policy. Python and a separate model download are unnecessary.
4. In **Welcome to Lecture Agent**, open **Google AI Studio** and use the [official API key guide](https://ai.google.dev/gemini-api/docs/api-key). Create a key in a project whose billing settings and limits you understand. Copy the key into the Gemini field and select **Save and continue**. The optional **Save and check access** action uses provider quota.
5. Play a lecture through the Windows default output, select **Record**, choose a subject, and start. Select **Finish** when you are done. Read **Learn** for Detailed Notes and **Revise** for the shorter study material.

Gemini is required by this build to start a new lecture. Groq and Cloudflare can be configured as optional backups. **Set up later** lets you open saved lectures. The app stores provider keys using Windows Credential Manager. If a connection stops working, open **Repair AI connections** from the Start menu. Keep keys out of screenshots and issue reports.

**Third-party costs.** Free application access does not make provider inference free. Providers set model access, quotas and billing separately. Use a provider project with billing disabled if you want its own billing controls to prevent paid usage. The app does not enforce a universal free-only route.

**Upgrading.** Use the same Windows user, back up important material, and install over the previous version. Use the [third-party notices index](THIRD_PARTY_NOTICES.md) for bundled components.
