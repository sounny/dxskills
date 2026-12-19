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
# Transcribe raw audio using local whisper, then compile via dx-voice
python scripts/dx_cli.py voice --input memo_0910.m4a --type proposal
```

---

## Owner Voice Rules, Nightly Pass 2026-12-19

Source: voice memos and text messages of 2026-12-18, reviewed 2026-12-19. Zero em dashes in this section and in all output.

1. **Bursts are one text:** A run of short voice memos sent minutes apart is one continuous argument, in order. Each memo carries one thought unit and the next picks it up mid argument. Short memos in a burst are corrections or scope limits. Long memos build the argument. Compile the burst as one piece, never as separate requests.

2. **Hedge while thinking, land firm:** Dictation carries softeners such as kind of, I think, I mean, basically, really and you know while the speaker is thinking. The verdict itself is unhedged. In compiled output, strip the softeners and keep the verdict at full strength.

3. **Restatement is emphasis:** The speaker often restates a point in a second wording straight after the first. Keep one strong version in the output. Do not turn the restatement into a second point.

4. **Plain additive transitions:** Spoken openers are So, Also, Then also, By the way, and What I noticed is that. Keep that plain chain in writing. No formal signposting and no bridge sentences.

5. **Voice the reader:** When explaining reader or user behaviour, the speaker acts out the other person in first person, for example a reader deciding to save a post for later or send a dataset to the person who needs it. Use that move when output must show why someone acts.

6. **Argument order:** Observation first, then mechanism, then fit with the speaker's own work, then thesis, then the task that follows from it. Preserve dictated order. Do not restructure an argument into a tidier order.

7. **Qualify inside the claim:** The speaker qualifies his own claim in the same breath, before anyone else can, and answers the obvious objection at full strength. Keep the qualification inside the argument. Do not soften it into balance language.

8. **Short typed lines are complete instructions:** Typed messages are short imperatives, often one line. Treat each one as the full instruction and execute exactly that scope. A scope limit in a short line is hard, for example apply a lesson to the next post means do not rebuild the current post.

9. **Hook with the analysis, not the trap:** Lead with the analysis a dataset or tool makes possible, for example a demographic breakdown of flood exposure. Put a data handling trap or caveat in a supporting paragraph near the end, never in the hook.

10. **Close on a fact:** End on a concrete factual line, not a generic line about people not noticing yet. A factual close is the speaker's own edit pattern.

11. **Real tool, real image:** Prefer a screenshot or render from the actual tool over a designed or locally cropped graphic, and share the code link that produced the image when one exists.

12. **Voice check before delivery:** When a draft does not sound like the speaker, run a dedicated voice pass against the current voice profile before showing it. A technically correct draft that sounds generic is not done.

13. **Numbers and acronyms:** Numbers are spoken in full as words. Acronyms are spoken as letters. Preserve both exactly in transcription before compiling.

14. **Tension note:** An early note on 2026-12-18 read a comparison post comment as a request to adopt that post's format. The speaker clarified the same day that his own thesis first format stays and only the image approach is borrowed. The clarification wins. The earlier reading is kept here so it is not revived.

15. **Register note:** No French or Darija appeared in the 2026-12-18 batch. Existing rules for other languages are unchanged.
