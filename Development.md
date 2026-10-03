**English** · [[Türkçe|Geliştirme]]

## Upgrading dependency versions

All versions live in the `TRANSCRIPTOR_*_TAG` variables at the top of
`cmake/dependencies.cmake`. The one thing to watch: **llama.cpp and whisper.cpp
share the same ggml.** llama.cpp is fetched first and defines the `ggml`
targets; whisper.cpp reuses the existing one. Pin them to dates far apart and
the ggml API will not match. Upgrade them together, to nearby versions.

llama.cpp's C API also changes often; `src/llm/llama_backend.cpp` uses the
current `llama_model_load_from_file` / `llama_init_from_model` /
`llama_sampler_chain` API. Going back to a much older tag means adapting it.

**sherpa-onnx** was not designed to be embedded: its CMakeLists assumes
`CMAKE_SOURCE_DIR` is its own root. `cmake/dependencies.cmake` works around
this three ways — (1) the `SOURCE_SUBDIR` trick to download first and
`add_subdirectory` manually, (2) adding its own `cmake/` folder to
`CMAKE_MODULE_PATH`, (3) adding its source root to `include_directories`. Its
sub-dependencies also declare `cmake_minimum_required` versions CMake 4
rejects, so that subtree gets `CMAKE_POLICY_VERSION_MINIMUM=3.5`. Check whether
these are still necessary (or sufficient) when upgrading.

Speaker separation is written against sherpa-onnx's **C** API (`c-api.h`); the
C++ wrapper (`cxx-api.h`) does not cover diarization.

## Project layout

```
src/
  main.cpp              Entry point, --check, window/browser choice
  config.*              JSON settings (Settings)
  device.*              GPU detection (via the ggml backend registry)
  audio/                miniaudio: source list, capture, recording/mixing, decoding
  stt/whisper_stt.*     whisper.cpp wrapper, word-level timestamps
  diarize/diarizer.*    sherpa-onnx speaker separation
  llm/                  templates + embedded llama.cpp + OpenAI-compatible client
  pipeline/processor.*  transcribe → diarize → speaker attribution
  app/                  AppState, the /api/* server, native window, tray, embedded assets
  util/                 paths, export, library, language, downloads, model registry
web/                    Interface (compiled into the binary at build time)
  index.html            Markup; translatable strings tagged with data-i18n
  app.js                All interface logic
  i18n.js               en/tr dictionary and the language applier
  style.css             Theme (light/dark), layout
```
