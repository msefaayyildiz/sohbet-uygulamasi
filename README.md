# Sohbet Uygulaması

> **Geliştirme aşamasında.** Uygulama henüz yayında değil; özellikler ve arayüz değişebilir. Adı da geçicidir. Bu sayfa yalnızca tanıtım içindir, kaynak kodu paylaşılmıyor.

Discord benzeri masaüstü sohbet uygulaması: sunucular, yazı ve ses kanalları, özel mesaj ve arama, kamera, ekran paylaşımı.

## Görseller

Görseller çalışan uygulamadan, iki istemci aynı odaya bağlıyken alındı. Hesaplar örnektir; kamera yerine test videosu kullanıldı.

### Ekran paylaşımı

Ada bir penceresini paylaşıyor, Deniz izliyor. İkisinin kamerası da açık.

![Ses odasında ekran paylaşımı ve altında iki kamera görüntüsü](gorseller/ekran-paylasimi.png)

### Kamera

![Aynı ses odasında iki kişinin kamera görüntüsü](gorseller/kamera.png)

### Yazılı sohbet

![Yazı kanalında yanıt, bahsetme ve tepki içeren mesajlar](gorseller/sohbet.png)

## Neler var

- **Sunucular:** sunucu oluşturma, davet koduyla katılma, yazı ve ses kanalları.
- **Roller:** yönetici ve özel roller; her rolün adı, rengi ve yetkileri seçilir.
- **Mesajlaşma:** tepki, yanıt, düzenleme, silme, dosya ve resim gönderme, bahsetme, okunmamış işareti, masaüstü bildirimi.
- **Ses ve görüntü:** ses odaları, kamera, ekran ya da pencere paylaşımı, kişi başına ses düzeyi, gürültü ve yankı engelleme, bas konuş.
- **Oda yönetimi:** yetkili kişi başkasını susturabilir, sağırlaştırabilir, başka odaya taşıyabilir.
- **Arkadaşlar:** arkadaşlık isteği, özel mesaj, arama, engelleme.

## Teknolojiler

TypeScript, Electron, React, Node.js, Express, Socket.io, LiveKit (WebRTC), SQLite
