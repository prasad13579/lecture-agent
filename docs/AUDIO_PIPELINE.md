# Hybrid audio and ASR pipeline

[Back to README](../README.md)

The active recorder captures the default Windows playback endpoint with WASAPI loopback via SoundCard. It processes mono 16 kHz audio, requests a 16,000-frame device buffer and reads 8,000 frames per iteration. The requested buffer capacity is not necessarily the actual device capacity.

```mermaid
flowchart TD
    A["Default Windows playback"] --> B["WASAPI loopback"]
    B --> Q["Bounded writer queue"]
    Q --> W["PCM WAV writer"]
    W --> N["Rotate at five minutes"]
    N --> C["Closed segment"]
    C --> R["Background ASR via Brain"]
    R --> P["Segment transcript checkpoint"]
    P --> T["Ordered transcript assembly"]
    T --> V{"Verification passes?"}
    V -->|Yes| D["Eligible WAV cleanup and note generation"]
    V -->|No| K["Retain data for retry"]
```

## Capture and recovery

The writer uses a bounded queue of 120 blocks, converts audio to signed little-endian 16-bit PCM, updates WAV headers and synchronizes persistent writes. It switches writers before sending the old segment to a single ASR worker; this avoids waiting on cloud processing before continuing capture. Finish or pause hands off the tail and drains outstanding work.

Endpoint switching closes the previous stream before opening the new default endpoint. Recoverable gaps produce paced reconnect attempts and elapsed-time silence. Silence preserves timing, not missing speech. Fatal capture/writer failures stop and retain available data. Physical wired/Bluetooth switching acceptance remains open.

## Transcription routes

| Route | Execution |
|---|---|
| Phonon-2 | Local native CPU process, valid nonblank JSON required; provisioned runtime and weights needed |
| Groq Whisper | Approved Large V3/Turbo candidates, 30-second windows with 3-second overlap, boundary deduplication |
| Deepgram Nova-3 | Closed segment WAV, English smart formatting, best nonblank alternative |

Automatic routing may fall back to cloud if the local route fails. The cloud paths shown use English ASR options; note-output language support is separate. Cloud overrides intentionally exclude local-first behavior.

The backend reuses saved checkpoints, retries missing segments, atomically publishes the assembled transcript, independently verifies sequence completeness and only then deletes eligible source audio. This protects against equating a nonempty transcript with a complete transcript.

## Evidence

A historical 76.025-minute fixture recorded cached Phonon-2 at 415.284 seconds versus Whisper-small at 1009.837 seconds. See [benchmarks](BENCHMARKS.md). The fresh Brain test used a mocked native subprocess; it did not remeasure speech accuracy.

Private audit references: lecture_loopback.py DefaultOutputRecorder (24), record (85); lecture_audio_writer.py LectureAudioWriter (174); lecture_session.py record_segment (255), _expected_transcript (461), _verify_complete_transcript (488); lecture_transcriber.py _transcribe_groq (214), _transcribe_phonon (535), _transcribe_deepgram (639), transcribe_lecture (762).
