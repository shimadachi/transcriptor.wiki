**English** · [[Türkçe|Kullanım]]

## Note templates

Settings → **Note templates** lets you edit a built-in template's system
prompt, attach persistent context to it (e.g. "Our company is Acme; focus on
decisions"), or write your own with **+ New template**. Your templates appear
in the menu next to the built-ins and are stored under `custom_templates` in
`config.json`.

## Library

The **Library** tab lists every session folder under the output directory,
newest first, and shows the one you pick: the transcript (with speakers and
timestamps, straight from `transcript.json`), the summary, and a player for
whatever audio was saved. Nothing is indexed — the folder on disk is the whole
database, so a session you copy in appears and one you delete disappears.

While the audio plays, the transcript follows it: the line being spoken is lit
and kept in view, and a click on any timestamp jumps the player there. The last
button in the transport switches the following off for reading at your own pace,
and remembers that you did.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/shimadachi/transcriptor/images/library-light-en.webp" width="900"
       alt="The Library tab in the light theme, 15 seconds into playback, with the line being spoken highlighted in the transcript">
</p>

## Settings

Settings runs general to specific. **General** (interface language, appearance,
spoken and summary language, Whisper model, speaker separation), **Output &
Automation**, **Summarizer** and **Note templates** sit at the top; everything
that only matters when something needs tuning — device selection, model file
paths, gains, clustering thresholds, context size, GPU layers — is folded into
**Advanced** at the bottom.

## Interface language

Settings → **General** → **Interface language**. The choice is written to
`ui_language` in `config.json`, and mirrored in `localStorage` so the first
paint does not flash; the light/dark theme (`ui_theme`, which also accepts
`system`) works the same way. English is the default. Summary language
(`summary_language`) is separate: an English interface can produce Turkish
summaries.

## Configuration

`config.json` sits one level above the models folder. Environment variables:
`TRANSCRIPTOR_HOST`, `TRANSCRIPTOR_PORT`, `TRANSCRIPTOR_OUTPUT_DIR`,
`TRANSCRIPTOR_MODELS_DIR`, `TRANSCRIPTOR_LLM_BASE_URL`,
`TRANSCRIPTOR_LLM_MODEL`, `TRANSCRIPTOR_LLM_MODEL_PATH`,
`TRANSCRIPTOR_WHISPER_MODEL`, `TRANSCRIPTOR_DEVICE`,
`TRANSCRIPTOR_NO_DIARIZE`, `TRANSCRIPTOR_LLAMA_VERBOSE`.
