# Intake status

## Located in the supplied Google Drive folder

| Input | Type | Listed size | Intake status |
|---|---|---:|---|
| `script` | Google Docs document | 9,427 bytes (Drive listing) | Text access confirmed; complete text has not yet been mirrored into this repository. |
| `At_Nombor_Ghor_Ultra_Detailed_Storyboard.md` | Markdown | 90,360 bytes | Full 834-line attachment copied to `source/At_Nombor_Ghor_Ultra_Detailed_Storyboard.md`; SHA-256: `3b31054fa05a7147c292f41ec1e063da5b73b3c3113dcac0903c66e878809915`. Remote blob size and Git blob SHA verified at commit `25d22daf56a850805218d3a1bd98ba2e58e9fccc`. |
| `Narration.wav` | WAV audio | 49,859,564 bytes | File identity/size confirmed; audio stream has not yet been analyzed. |

## Required next intake checks

- Read and preserve the entire script and storyboard without altering source files.
- Inspect the WAV header and audio stream: duration, sample rate, channels, codec/PCM subtype, and any leading/trailing silence or sync issue.
- Transcribe and align the Bengali narration; use word-level alignment if reliable, otherwise document the achieved timing granularity.
- Compare storyboard narration anchors and scenes against the actual transcript/audio; log conflicts rather than inventing spoken content.
- Create `audio_analysis.md`, `transcript.md`, `sentence_times.json`, `dialogue_map.json`, and `shot_timing.json` only after the audio is measured.

## Current limitations

The connected Drive tools returned readable text/metadata but did not provide a workspace file path or a chunked binary download path for the WAV. No audio properties beyond its file name, MIME type, and listed size are claimed here. Source files are authorized for public repository backup but are not yet copied into this repository; the backup manifest must be updated after each verified transfer.
