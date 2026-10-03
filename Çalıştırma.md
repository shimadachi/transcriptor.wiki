[[English|Running]] · **Türkçe**

## Çalıştırma

Binary'yi çalıştırın; pencere açılır. Konsoldan:

```bash
./transcriptor              # pencereyi aç
./transcriptor --check      # başsız teşhis (cihaz, ses kaynakları, modeller)
./transcriptor --no-window  # sadece sunucu; varsayılan tarayıcıda aç
./transcriptor --port 5005
```

Windows ve Linux'ta uygulama sistem tepsisinde de durur. Pencereyi simge
durumuna küçültmek onu tepsiye gizler; geri getirmek için simgeye tıklayın, ya
da pencereyi açmadan kaydı başlatmak, durdurmak veya duraklatmak için sağ
tıklayın. Pencereyi kapatmak yine uygulamadan çıkar. Ayarlar → Genel → Sistem
tepsisi bunun ne kadarını istediğinizi seçer: tepsiye küçült (varsayılan),
simge tepside kalsın ama görev çubuğuna küçült, ya da tepside hiç simge olmasın. Linux'ta simge için
StatusNotifierItem gösteren bir panel gerekir — KDE Plasma gösterir, GNOME'da
AppIndicator eklentisi gerekir — ve uygulamaya küçültüldüğünün hiç
bildirilmediği Wayland'da gizlemeyi simgenin menüsündeki "Tepsiye gizle" yapar.
Simgeyi gösterecek bir panel yoksa küçültme her zamanki gibi çalışır.

## Ses kaydı

- **Windows:** WASAPI loopback — herhangi bir çıkış aygıtının sesi doğrudan
  kaydedilir. Kaynak listesinde tüm hoparlörler görünür.
- **Linux:** PipeWire/PulseAudio monitor kaynakları loopback olarak listelenir.
- **macOS:** İşletim sistemi sistem sesini doğrudan kaydettirmez. Sanal bir
  çıkış aygıtı gerekir:
  ```bash
  brew install blackhole-2ch
  ```
  Ardından Ses Ayarları'ndan çoklu çıkış aygıtı kurup kaynak olarak BlackHole'ü
  seçin. Uygulama bunu algılar ve loopback olarak işaretler; kurulu değilse
  arayüzde açıklayıcı bir uyarı çıkar. (Mikrofon kaydı her platformda çalışır.)

Kaynak satırından ikinci bir **mikrofon** seçerseniz sistem sesine gerçek
zamanlı karıştırılır; kazançlar ve tepe sınırlayıcı ayarlardan yönetilir.
