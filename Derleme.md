[[English|Building]] · **Türkçe**

## Gereksinimler

- CMake ≥ 3.21, Ninja (ya da Visual Studio 2022), C++17 derleyici
- Git (bağımlılıklar `FetchContent` ile kaynaktan derlenir)
- İlk derlemede ~2 GB indirme + 10–25 dk derleme süresi (llama.cpp + whisper.cpp
  + sherpa-onnx). Sonraki derlemeler saniyeler sürer.

Platforma özel:

- **Windows:** Visual Studio 2022 Build Tools. Pencere için **WebView2 Runtime**
  (Windows 11'de kurulu gelir; Windows 10'da Microsoft'un dağıttığı Evergreen
  runtime gerekir).
- **macOS:** Xcode Command Line Tools. Ek çalışma zamanı gerekmez.
- **Linux:** `libgtk-3-dev` + `libwebkit2gtk-4.1-dev` (native pencere için),
  PipeWire ya da PulseAudio.

## Derleme

```bash
# Linux
cmake --preset linux        && cmake --build --preset linux
cmake --preset linux-cuda   && cmake --build --preset linux-cuda     # NVIDIA
cmake --preset linux-vulkan && cmake --build --preset linux-vulkan   # AMD/Intel

# macOS (Apple Silicon — Metal açık)
cmake --preset mac-arm64    && cmake --build --preset mac-arm64
# macOS (Intel)
cmake --preset mac-x64      && cmake --build --preset mac-x64

# Windows
cmake --preset win-msvc     && cmake --build --preset win-msvc
cmake --preset win-cuda     && cmake --build --preset win-cuda       # NVIDIA
cmake --preset win-vulkan   && cmake --build --preset win-vulkan     # AMD/Intel
```

Her satırdaki iki komut da gerekli: ilki (`cmake --preset …`) yalnızca
yapılandırır, derlemeyi ikincisi (`cmake --build --preset …`) yapar. Her preset
kendi `build/<preset>/` klasörüne yazar; başka bir klasördeki eski binary
güncellenmez.

Web arayüzü (`web/`) binary'nin içine gömülür — `index.html`/`app.js`/`style.css`
değişince yeniden derlemeden arayüzde görünmez.

Çıktı:

- Linux: `build/<preset>/transcriptor`
- macOS: `build/<preset>/transcriptor.app`
- Windows: `build/<preset>/transcriptor.exe`

Dağıtılabilir paket için: `cd build/<preset> && cpack`
(Windows → `.zip`, macOS → `.dmg`, Linux → `.tar.gz`).

### Hazır yapılar (CI)

Her preset kendi iş akışında, kendi işletim sistemi üzerinde derlenir. Rozete
tıklayınca o hedefin çalışmalarına gidersiniz; paketler her çalışmanın
**Artifacts** bölümünden inebilir.

| Preset | Runner | Durum |
|---|---|---|
| `linux` | ubuntu-latest | [![linux](https://github.com/shimadachi/transcriptor/actions/workflows/linux.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux.yml) |
| `linux-cuda` | ubuntu-latest | [![linux-cuda](https://github.com/shimadachi/transcriptor/actions/workflows/linux-cuda.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux-cuda.yml) |
| `linux-vulkan` | ubuntu-latest | [![linux-vulkan](https://github.com/shimadachi/transcriptor/actions/workflows/linux-vulkan.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/linux-vulkan.yml) |
| `mac-arm64` | macos-14 | [![mac-arm64](https://github.com/shimadachi/transcriptor/actions/workflows/mac-arm64.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/mac-arm64.yml) |
| `mac-x64` | macos-15-intel | [![mac-x64](https://github.com/shimadachi/transcriptor/actions/workflows/mac-x64.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/mac-x64.yml) |
| `win-msvc` | windows-2022 | [![win-msvc](https://github.com/shimadachi/transcriptor/actions/workflows/win-msvc.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-msvc.yml) |
| `win-cuda` | windows-2022 | [![win-cuda](https://github.com/shimadachi/transcriptor/actions/workflows/win-cuda.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-cuda.yml) |
| `win-vulkan` | windows-2022 | [![win-vulkan](https://github.com/shimadachi/transcriptor/actions/workflows/win-vulkan.yml/badge.svg)](https://github.com/shimadachi/transcriptor/actions/workflows/win-vulkan.yml) |

CI yalnızca derler, çalıştırmaz; GPU yapıları için ilgili CUDA ya da Vulkan
sürücüsüne sahip bir makine gerekir.

CUDA presetini **derlemek** için `nvcc` PATH'te olmalı (ya da
`-DCMAKE_CUDA_COMPILER=/nvcc/yolu`).

CUDA yapısını **çalıştırmak** için [CUDA
Toolkit](https://developer.nvidia.com/cuda-downloads) 13.x kurulu olmalı,
NVIDIA sürücüsü 580 veya üstü olmalı ve kart Turing ya da daha yeni olmalıdır
(RTX 20xx, GTX 16xx ve üstü). Paket `cudart` / `cublas` / `cublasLt`
kütüphanelerini taşımaz: bunlar sürücüyle değil toolkit'le gelir ve tek başına
cuBLAS neredeyse bir gigabayt tutuyor, bu da CUDA indirmesini diğerlerinin
yaklaşık on katı yapıyordu. Toolkit yoksa uygulama hiç açılmaz ve hangi
kütüphaneyi aradığını söyler: `libcudart.so.13: cannot open shared object
file` ya da `cudart64_13.dll was not found`. 12.x toolkit de aynı hatayı verir
— kütüphaneleri farklı bir ana sürüm taşır ve 12.x artık desteklenmiyor.

İndireceğiniz paketi seçmeden önce: Vulkan yapısı NVIDIA kartlarında da
çalışır, çünkü Vulkan uygulamasını sürücünün kendisi getirir ve o sürücünün
ötesinde hiçbir kurulum istemez. CUDA daha hızlıdır; Vulkan sizden daha azını
ister.

#### CUDA yapıları hangi NVIDIA GPU'larını kapsar

`cmake/dependencies.cmake`, `CMAKE_CUDA_ARCHITECTURES` değerini ggml'e
bırakmak yerine sabitler. nvcc her çekirdeği her mimari için ayrı ayrı
derlediğinden, bu listenin uzunluğu neredeyse tüm derleme süresine eşittir:
126 CUDA dosyası boyunca, büyük bir çekirdek için mimari başına yaklaşık 31
saniye.

| Mimari | Kartlar | Nasıl gönderiliyor |
|---|---|---|
| Turing | RTX 20xx, GTX 16xx | yerel SASS + PTX |
| Ampere | RTX 30xx | yerel SASS |
| Ada | RTX 40xx | yerel SASS |
| Blackwell | RTX 50xx | yerel SASS |
| diğer her şey | A100, H100, gelecekteki GPU'lar | PTX, ilk çalıştırmada JIT |

Tablodaki her tüketici kartı önceden derlenmiş kod çalıştırır; ilk açılışta
JIT beklemesi olmaz. Turing satırı ayrıca PTX taşır ve sürücü bunu listede
açıkça yer almayan daha yeni GPU'lar için derleyebilir — veri merkezi
kartlarını ve gelecekteki donanımı çalışır tutan şey budur.

CI, CUDA **13.3.1** ile derler ve tabanı CUDA 13 belirler: Maxwell, Pascal ve
Volta'yı tamamen kaldırdı, bu yüzden GTX 9xx ve 10xx, Titan V ve V100 için CUDA
yapısı yoktur — bu kartlarda Vulkan yapısı çalışır. Yerel kodu olan kartlar
580+ sürücü ister; PTX'i JIT ile derleyenler ise en az 13.3 toolkit'i kadar
yeni bir sürücü ister.

`TRANSCRIPTOR_NATIVE=ON` ile derlerseniz liste yerini `native`'e bırakır: tek
mimari, derlemeyi yapan makineninki. Derlemesi çok daha hızlıdır, başka yerde
çalışmaz.

### Derleme seçenekleri

| Seçenek | Varsayılan | Ne yapar |
|---|---|---|
| `TRANSCRIPTOR_DIARIZE` | ON | Konuşmacı ayrımı (sherpa-onnx + ONNX Runtime). OFF ederseniz derleme hızlanır, metin etiketsiz üretilir. |
| `TRANSCRIPTOR_WEBVIEW` | ON | Native pencere. OFF → tarayıcıda açılır. |
| `TRANSCRIPTOR_CUDA` / `TRANSCRIPTOR_VULKAN` / `TRANSCRIPTOR_METAL` | OFF / OFF / macOS'ta ON | GPU hızlandırma. Hem STT hem özetleyici aynı ayarı kullanır. |
| `TRANSCRIPTOR_NATIVE` | OFF | Yalnızca x86. ON, CPU backend'ini `-march=native` ile derler; daha hızlıdır ama *sadece* onu derleyen makineye benzer bir CPU'da çalışır. Derlemenin taşınabilir kalması için varsayılan kapalıdır; başkasına vereceğiniz bir binary için asla açmayın. |
