[[English|Models]] · **Türkçe**

## Modeller

Hiçbir model binary'ye gömülü değildir. Konuşma modeli Ayarlar → Genel'den
elle seçilip indirilir; varsayılan yoktur ve metne dönüştürme hiçbir şey
indirmez. Konuşma algılayıcı konuşma modeliyle birlikte iner, onsuz bir
kurulumda da stüdyo indirmeyi önerir; konuşmacı ayrımı modelleri bir kayıt
onları ilk kez kullandığında iner. İndirme için `curl` kullanılır — Windows 10 1803+, macOS ve Linux'ta hazır gelir.

| Model | Boyut | Ne zaman |
|---|---|---|
| Whisper `tiny` … `large-v3` | 74 MB – 2.9 GB | Ayarlar'dan seçilip indirilir |
| Silero VAD v5.1.2 (GGML) | ~0,8 MB | Konuşma modeliyle ya da stüdyonun önerisiyle |
| pyannote segmentation-3.0 (ONNX) | ~6 MB | İlk konuşmacı ayrımında |
| 3D-Speaker CAM++ ses izi | ~27 MB | İlk konuşmacı ayrımında |

Konuşma modelleri, küçükten iyiye: `tiny` ve `base` sesin geldiğini denemek
için; `small` gerçek bir konuşmayı verebileceğiniz en hafif model; `medium`
aksanlarda ve üst üste konuşmalarda belirgin biçimde daha iyi;
`large-v3-turbo` önerilen seçim — `large-v3` doğruluğuna yakın, çok daha kısa
sürede ve yarı boyutta; `large-v3` en doğrusu ve en yavaşı.

Konuşma algılayıcı bir tercih değil, o yüzden Ayarlar'da yok. Whisper
sessizlikte halüsinasyon görür: eğitim verisinin büyük bölümü toplanmış
altyazılardır ve bunların pek çoğu sessiz bir kapanış karesine bindirilmiş
çevirmen künyesiyle biter; sessiz ses de modele o künyeyi yazdırır. Türkçe
kayıtlarda "Altyazı M.K." ya da bir kanalın sesli betimleme anonsu çıkar. Bu,
kod çözücünün kendi eşiklerinin yakalayabileceği bir güven sorunu değildir:
bu cümleler ezberlenmiştir ve gerçek konuşma kadar yüksek güvenle çözülür, üstelik
bir halüsinasyon 30 saniyelik pencerenin tamamını doldurup içindeki konuşmayı
da götürebilir. Algılayıcı önce çalışınca kod çözücünün gördüğü tek şey konuşma
olur. Dosya yoksa dönüştürme eskisi gibi, algılayıcısız sürer.

Konum: `%APPDATA%\Transcriptor\models` (Windows),
`~/Library/Application Support/Transcriptor/models` (macOS),
`~/.config/Transcriptor/models` (Linux). `TRANSCRIPTOR_MODELS_DIR` ile değiştirilir.

Önceden indirmek için: `./scripts/fetch_models.sh` ya da
`.\scripts\fetch_models.ps1`.

**pyannote için HuggingFace token gerekmez** — kullanılan ONNX çıktısı açık
erişimlidir.

### Özetleyici modeli (GGUF)

Gömülü llama.cpp bir GGUF dosyası bekler. En kolayı Ayarlar → Özetleyici →
**Hazır model indir**: listeden bir model seçip **İndir** deyin, dosya modeller
klasörüne inip otomatik olarak seçilir. Hiçbiri binary'ye gömülü değildir,
indirme isteğe bağlıdır.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/shimadachi/transcriptor/images/settings-llm-tr.webp" width="480"
       alt="Ayarlar, Özetleyici sekmesi: gömülü llama.cpp kipi, Qwen3.5 4B seçili hazır model listesi ve kullanılan GGUF modeli">
</p>

| Model | Boyut | Not |
| --- | --- | --- |
| Qwen3.5 4B Instruct `Q4_K_M` | ~2.6 GB | Önerilen — kalite/boyut dengesi |
| Qwen3.5 2B Instruct `Q4_K_M` | ~1.2 GB | 4 GB VRAM ya da salt CPU |
| Qwen3.5 0.8B Instruct `Q4_K_M` | ~0.5 GB | En küçük, en kaba özet |
| Gemma 4 E2B Instruct `Q4_K_M` | ~2.9 GB | Google Gemma 4, küçük sürüm |
| Gemma 4 E4B Instruct `Q4_K_M` | ~4.6 GB | 8 GB VRAM ister |
| Qwen2.5 7B Instruct `Q4_K_M` | ~4.4 GB | Eski varsayılan |

Elle indirmeyi tercih ederseniz modeller klasörüne bir `.gguf` koyup Ayarlar →
Özetleyici → **Tara** demeniz de yeterli.

LM Studio'yu tercih ederseniz Ayarlar → Özetleyici → **Uzak sunucu** seçip
`http://127.0.0.1:1234/v1` yazın.

## VRAM yönetimi

Modeller sırayla yüklenir: modelleri uygulama tuttuğu için STT
başlamadan önce LLM ağırlıkları, özet başlamadan önce whisper ağırlıkları
doğrudan bırakılır.
Ayarlar → **VRAM'i sıraya koy** ile kapatılabilir.

Uzun kayıtlar bağlam penceresine sığmazsa özetleyici otomatik olarak parça
parça not çıkarıp sonra bunları birleştirir.
