[[English|Using the app]] · **Türkçe**

## Not şablonları

Ayarlar → **Not şablonları** altından hazır şablonların sistem promptunu
düzenleyebilir, her birine kalıcı bir bağlam ekleyebilir (örn. "Şirketimiz
Acme; kararlara odaklan") ya da **+ Yeni şablon** ile kendi şablonunuzu
yazabilirsiniz. Kendi şablonlarınız hazır olanların yanında menüde görünür ve
`config.json` içinde `custom_templates` altında saklanır.

## Arşiv

**Arşiv** sekmesi, çıktı klasöründeki tüm oturum klasörlerini en yeniden eskiye
listeler; seçtiğinizi gösterir: metin (konuşmacı ve zaman damgalarıyla, doğrudan
`transcript.json`'dan), özet ve saklanmış sesin oynatıcısı. Hiçbir şey
indekslenmez — veritabanı diskteki klasörün kendisidir; dışarıdan kopyaladığınız
bir oturum listede belirir, sildiğiniz kaybolur.

Ses çalarken metin onu takip eder: konuşulan satır vurgulanır ve ekranda
tutulur; herhangi bir zaman damgasına tıklamak oynatıcıyı oraya götürür.
Oynatma çubuğundaki son düğme bu takibi kapatır, böylece metni kendi hızınızda
okuyabilirsiniz; tercihiniz hatırlanır.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/shimadachi/transcriptor/images/library-light-tr.webp" width="900"
       alt="Aydınlık temada Arşiv sekmesi: oynatmanın 15. saniyesi, metinde o an konuşulan satır vurgulu">
</p>

## Ayarlar

Ayarlar genelden özele sıralanır. **Genel** (arayüz dili, görünüm, konuşma ve
özet dili, Whisper modeli, konuşmacı ayrımı), **Çıktı & Otomasyon**,
**Özetleyici** ve **Not şablonları** üstte durur; yalnızca ince ayar
gerektiğinde önemli olan her şey — cihaz seçimi, model dosya yolları,
kazançlar, ayrım eşiği, bağlam boyutu, GPU katmanları — en alttaki
**Gelişmiş** başlığının altındadır.

## Arayüz dili

Ayarlar → **Genel** → **Arayüz dili**. Seçim `config.json`'daki `ui_language`
alanına yazılır, ilk boyamada titremesin diye `localStorage`'da da tutulur;
aydınlık/karanlık tema (`ui_theme`, `system` değerini de alır) aynı şekilde
çalışır. Varsayılan İngilizce'dir. Özet dili (`summary_language`) ayrıdır:
arayüz İngilizce, özetler Türkçe olabilir.

## Yapılandırma

`config.json`, modellerle aynı klasörün üstünde tutulur. Ortam değişkenleri:
`TRANSCRIPTOR_HOST`, `TRANSCRIPTOR_PORT`, `TRANSCRIPTOR_OUTPUT_DIR`, `TRANSCRIPTOR_MODELS_DIR`, `TRANSCRIPTOR_LLM_BASE_URL`,
`TRANSCRIPTOR_LLM_MODEL`, `TRANSCRIPTOR_LLM_MODEL_PATH`, `TRANSCRIPTOR_WHISPER_MODEL`, `TRANSCRIPTOR_DEVICE`,
`TRANSCRIPTOR_NO_DIARIZE`, `TRANSCRIPTOR_LLAMA_VERBOSE`.
