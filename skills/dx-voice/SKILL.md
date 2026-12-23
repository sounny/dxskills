---
name: dx-voice
version: 0.2.0
description: Speech-to-Architecture pipeline. Converts raw audio dictation, meeting recordings, and voice memos directly into structured Markdown deliverables using local Whisper transcription and cognitive compilation.
triggers:
  commands:
    - "/dx voice"
  natural_language:
    - "Transcribe and structure this audio"
    - "Turn this voice memo into a project plan"
    - "Compile speech dictation into a document"
parameters:
  input:
    type: string
    description: Audio file path (.mp3, .wav, .m4a, .ogg) or raw transcribed text (.srt, .vtt, .txt).
    required: true
  target_format:
    type: string
    enum:
      - auto
      - proposal
      - spec
      - email
      - storyboard
    default: auto
    description: Target deliverable structure.
runtime_flags:
  silent_polish: true
  zero_em_dashes: true
  phonetic_normalization: true
  strip_disfluencies: true
output_contract:
  format: markdown
  required_elements:
    - "Stripped speech disfluencies (um, uh, like, you know)"
    - "Phonetic correction of spatial and technical jargon"
    - "Direct mapping into structured Markdown architecture or email"
    - "Zero em dashes throughout the output"
---

# `dx-voice`: Speech-to-Architecture

> **Interactive Web Playground:** [https://dxskills.sounny.com](https://dxskills.sounny.com)

Voice dictation is the natural high-bandwidth input channel for non-linear thinkers. Speech completely bypasses the fine motor and orthographic bottlenecks of keyboards. The `dx-voice` skill takes raw audio files or speech transcripts and directly compiles them into structured, publication-ready Markdown deliverables.

---

## ⚡ Core Operational Heuristics

1. **Transcript Cleansing & Filler Stripping:**
   - Automatically strip out disfluencies: "um", "uh", "you know", "like", "so basically", and repetitive restarts.
   - Reconnect fragmented sentences broken by pauses or thinking breaths.
   - Never lose domain terminology, numbers, or technical keywords.

2. **Phonetic & Homophone Normalization:**
   - Apply phoneme correction heuristics to capture transcribed domain jargon accurately (e.g., converting "coral pleth" to "choropleth", "ice a crone" to "isochrone", and "light are" to "LiDAR").
   - Silently resolve phonetic ambiguities based on conversational context.

3. **Autonomous Deliverable Selection:**
   - Detects the intent of the speech automatically:
     - If describing a workflow or system architecture: generates an executable Mermaid flowchart (`dx-map` or `dx spec`).
     - If drafting a message: outputs a polished email in authentic voice (`dx-write`).
     - If discussing tasks: generates an action item matrix (`dx-dump`).
     - If an unscripted speech or presentation: generates a visual spatial storyboard (`dx storyboard`).

4. **The 2-Minute Voice Stream Pipeline (Richard Branson Archetype):**
   - Ingests chaotic 2-minute voice dictations or fragmented voice memos.
   - Filters out conversational disfluencies and clutter while strictly preserving facts and momentum.
   - Compiles the stream into a clean Mermaid system map, an executive brief, and concrete next actions with zero shorthand tax.

---

## 📋 Trigger & Usage

### Manual Trigger
- `/dx voice <audio file or transcript path>`
- `"Compile this voice memo into a proposal: <file>"`

### Example Command Flow
```bash
# Clean a transcript you paste in. This command reads transcript text, not audio.
python3 scripts/dx_cli.py voice "Um, so we should ship the notes on Friday."

# Compile a transcript file with the dx-voice script
python3 skills/dx-voice/scripts/voice_transcribe.py --input transcript.txt

# Transcribe an audio file with the same script (needs faster-whisper installed)
python3 skills/dx-voice/scripts/voice_transcribe.py --input memo_0910.m4a
```

---

## Dyslexia Friendly Output Rules

Every deliverable this skill produces follows the same reading rules, so a dyslexic reader can scan it fast and act on it without re-reading.

1. **Decision first:** Put the answer, verdict, or next action in the first lines. Explanation and evidence come after, never before.
2. **Short lines, short paragraphs:** One idea per sentence. Break long explanations into short paragraphs with clear headings.
3. **Plain words:** Use the common word when it carries the same meaning. Define a technical term the first time it appears.
4. **Consistent structure:** Keep the same section order and the same labels across documents, so the reader learns the shape once and reuses it.
5. **Lists over walls of text:** Use numbered steps for actions and short bullets for options. Never bury an action inside a dense paragraph.
6. **Numbers stay exact:** Copy names, dates, and figures character for character. Never round, guess, or fill a gap with a plausible value.
7. **Read aloud friendly:** Write sentences that survive text to speech. Avoid nested clauses, stacked abbreviations, and punctuation tricks that a screen reader mangles.
8. **One question at a time:** When input is missing, ask for the single most important piece first instead of sending a list of questions.
9. **No filler:** Skip greetings, praise openers, and closing pleasantries in compiled output. Start at the substance and end at the last useful line.
10. **Zero em dashes:** Use commas, periods, or parentheses instead. This holds for every output format, including email.
