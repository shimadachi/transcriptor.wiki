**English** · [[Türkçe|Modeller]]

## Models

No model is bundled. The speech model is chosen and downloaded by hand in
Settings → General — there is no default, and a transcription never fetches
anything. The voice detector comes with the speech model, and an install that
lacks it is offered it in the studio; the speaker-separation models arrive the
first time a recording uses them. Downloads go through `curl`, which ships with Windows 10 1803+, macOS, and
Linux:

| Model | Size | When |
|---|---|---|
| Whisper `tiny` … `large-v3` | 74 MB – 2.9 GB | Chosen and downloaded in Settings |
| Silero VAD v5.1.2 (GGML) | ~0.8 MB | With the speech model, or offered in the studio |
| pyannote segmentation-3.0 (ONNX) | ~6 MB | First speaker separation |
| 3D-Speaker CAM++ embedding | ~27 MB | First speaker separation |

The speech models, smallest to best: `tiny` and `base` are for checking that
audio arrives; `small` is the lightest one worth putting a real conversation
through; `medium` is clearly better on accents and crosstalk; `large-v3-turbo`
is the recommended default — close to `large-v3` at a fraction of the time and
half the size; `large-v3` is the most accurate and the slowest.

The voice detector is not a choice, which is why it is not in Settings. Whisper
hallucinates over silence — it was trained on scraped subtitles, and a great
many of those end with a translator credit laid over a silent end card, so
silent audio makes it reach for one. Turkish recordings get "Altyazı M.K." or a
broadcaster's audio-description disclaimer. It is not a confidence problem the
decoder's own thresholds can catch: the phrases are memorised and decode as
confidently as real speech, and a hallucination can fill a whole 30-second
window, taking the speech in it down as well. Running the detector first means
the decoder only ever sees speech. A transcription still runs without it, the
old way, when the file is missing.

Location: `%APPDATA%\Transcriptor\models` (Windows),
`~/Library/Application Support/Transcriptor/models` (macOS),
`~/.config/Transcriptor/models` (Linux). Override with
`TRANSCRIPTOR_MODELS_DIR`.

To fetch them ahead of time: `./scripts/fetch_models.sh` or
`.\scripts\fetch_models.ps1`.

**No HuggingFace token is needed for pyannote** — the ONNX export used here is
openly accessible.

### Summarizer model (GGUF)

The embedded llama.cpp expects a GGUF file. The easiest route is Settings →
Summarizer → **Download a ready-made model**: pick one and click **Download**;
it lands in the models folder and is selected automatically. Nothing is
bundled, and downloading is optional.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/shimadachi/transcriptor/images/settings-llm-en.webp" width="480"
       alt="Settings, Summarizer tab: embedded llama.cpp mode, the ready-made model picker with Qwen3.5 4B selected, and the GGUF model in use">
</p>

| Model | Size | Note |
| --- | --- | --- |
| Qwen3.5 4B Instruct `Q4_K_M` | ~2.6 GB | Recommended — quality/size balance |
| Qwen3.5 2B Instruct `Q4_K_M` | ~1.2 GB | 4 GB VRAM, or CPU only |
| Qwen3.5 0.8B Instruct `Q4_K_M` | ~0.5 GB | Smallest, roughest summaries |
| Gemma 4 E2B Instruct `Q4_K_M` | ~2.9 GB | Google Gemma 4, small variant |
| Gemma 4 E4B Instruct `Q4_K_M` | ~4.6 GB | Wants 8 GB VRAM |
| Qwen2.5 7B Instruct `Q4_K_M` | ~4.4 GB | Previous default |

If you prefer to download by hand, drop a `.gguf` into the models folder and
hit Settings → Summarizer → **Scan**.

To use LM Studio instead, pick Settings → Summarizer → **Remote server** and
enter `http://127.0.0.1:1234/v1`.

## VRAM management

The models load in sequence: because the app holds the weights itself, the LLM
is released before transcription starts and whisper is released before
summarizing does. Turn it off with Settings → **Sequence VRAM**.

When a recording does not fit the context window, the summarizer takes notes
chunk by chunk and merges them.
