[[English|Development]] · **Türkçe**

## Bağımlılık sürümlerini yükseltmek

Tüm sürümler `cmake/dependencies.cmake` başındaki `TRANSCRIPTOR_*_TAG` değişkenlerinde.
Dikkat edilmesi gereken tek nokta: **llama.cpp ve whisper.cpp aynı ggml'i
paylaşır.** llama.cpp önce çekilir ve `ggml` hedeflerini tanımlar; whisper.cpp
mevcut `ggml` hedefini yeniden kullanır. İkisini birbirinden çok uzak tarihlere
sabitlerseniz ggml API'si uyuşmaz. İkisini birlikte, yakın tarihli sürümlere
yükseltin.

llama.cpp'nin C API'si de sık değişir; `src/llm/llama_backend.cpp` mevcut
`llama_model_load_from_file` / `llama_init_from_model` / `llama_sampler_chain`
API'sini kullanır. Çok eski bir tag'e dönerseniz burası uyarlanmalıdır.

**sherpa-onnx** gömülmek üzere tasarlanmamış: CMakeLists'i `CMAKE_SOURCE_DIR`'i
kendi kökü sanıyor. `cmake/dependencies.cmake` bunu üç yamayla çözer —
(1) `SOURCE_SUBDIR` hilesiyle önce indirip sonra elle `add_subdirectory`,
(2) kendi `cmake/` klasörünü `CMAKE_MODULE_PATH`'e ekleme,
(3) kaynak kökünü `include_directories`'e ekleme. Ayrıca alt bağımlılıkları
CMake 4'ün reddettiği eski `cmake_minimum_required` sürümlerini bildirdiği için
o alt ağaca `CMAKE_POLICY_VERSION_MINIMUM=3.5` verilir. Sürüm yükseltirken
bunların hâlâ gerekli (ya da yeterli) olup olmadığını kontrol edin.

Konuşmacı ayrımı sherpa-onnx'in **C** API'siyle yazıldı (`c-api.h`); C++
sarmalayıcısı (`cxx-api.h`) diarization'ı kapsamıyor.

## Proje yapısı

```
src/
  main.cpp              Giriş noktası, --check, pencere/tarayıcı seçimi
  config.*              JSON ayarlar (Settings)
  device.*              GPU tespiti (ggml backend kayıt defteri üzerinden)
  audio/                miniaudio: kaynak listesi, yakalama, kayıt/mixleme, dosya çözme
  stt/whisper_stt.*     whisper.cpp sarmalayıcı, kelime zaman damgalı
  diarize/diarizer.*    sherpa-onnx konuşmacı ayrımı
  llm/                  şablonlar + gömülü llama.cpp + OpenAI uyumlu istemci
  pipeline/processor.*  transcribe → diarize → konuşmacı eşleme
  app/                  AppState, /api/* sunucusu, native pencere, tepsi, gömülü varlıklar
  util/                 yollar, dışa aktarma, arşiv, dil, indirme, model kayıt defteri
web/                    Arayüz (derleme sırasında binary'ye gömülür)
  index.html            İşaretleme; çevrilecek metinler data-i18n ile etiketli
  app.js                Tüm arayüz mantığı
  i18n.js               en/tr sözlüğü ve dil uygulayıcı
  style.css             Tema (aydınlık/karanlık), düzen
```
