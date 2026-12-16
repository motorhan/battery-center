# Battery Center — Çapraz Platform Çoklu Cihaz Pil Merkezi

> **Kapalı Kaynak Proje (Closed Source):** Bu depo, **Battery Center** uygulamasının herkese açık tanıtım, dokümantasyon, sürüm notları ve geri bildirim (Issues) merkezidir. Uygulamanın kaynak kodları kamuya açık değildir.

**Battery Center**, Apple, Windows, Android ve kablosuz Bluetooth / HID aksesuarlarınızın pil seviyelerini, şarj durumlarını ve düşük pil uyarılarını tek bir modern **neumorphic** arayüzde birleştiren çapraz platform pil takip uygulamasıdır.

---

## Neden Battery Center?

Günlük kullanımda telefon, tablet, dizüstü bilgisayar, kulaklık, saat, kalem ve kablosuz oyuncu faresi gibi birçok cihazın pil durumunu ayrı ayrı kontrol etmek gerekir. Battery Center tüm ekosistemlerdeki cihazlarınızı gerçek zamanlı olarak tek ekranda ve masaüstü/ana ekran widget'larında toplar.

---

## Öne Çıkan Özellikler

### Çoklu Ekosistem ve Cihaz Desteği
- **Apple Ekosistemi:** iPhone, iPad, Mac, Apple Watch, AirPods ve Apple Pencil pil takibi
- **Windows:** Dizüstü/PC pili ve bağlı Bluetooth cihazlarının otomatik algılanması
- **Android:** Telefon, tablet ve ana ekran widget'ı (arka plan güncelleme destekli)
- **Kablosuz Aksesuarlar & HID Sürücü Desteği:**
  - Bluetooth kulaklık, klavye ve fareler (yinelenen Hands-Free/A2DP girdilerini akıllı birleştirme)
  - AJAZZ kablosuz oyuncu fareleri (`AJ139`, `AJ159`, `AJ179` serileri) için harici sürücü gerektirmeyen doğrudan Windows HID pil ve şarj durumu okuma

### Gerçek Zamanlı Senkronizasyon & Çevrimdışı Çalışma
- **Canlı Bulut Akışı:** Server-Sent Events (SSE) ile tüm cihazlarda anlık pil yüzdesi ve şarj durumu güncellemesi
- **Arka Plan Raporlama:** Periyodik hafif arka plan senkronizasyonu; bağlantı kesildiğinde otomatik yeniden bağlanma
- **Yerel (Offline) Mod:** Hesap veya bulut bağlantısı olmadan da yerel cihazlarınızı takip etme imkânı
- **Akıllı Düşük Pil Uyarıları:** Kritik seviyelere inen cihazlar için görsel ve sistem tepsisi bildirimleri

### Modern Arayüz & Masaüstü Deneyimi
- **Neumorphic Web / PWA Arayüzü:** Açık ve koyu tema desteği, cihaz türüne özel kart ve ürün görselleri
- **Masaüstü Widget'ı & Sistem Tepsisi:** Windows ve macOS için çerçevesiz mini masaüstü widget penceresi ve düşük pil durumuna duyarlı tepsi simgesi

---

## Desteklenen Platformlar

| Platform | Kapsam |
|---|---|
| **Windows** | Masaüstü uygulaması, çerçevesiz masaüstü widget'ı, sistem tepsisi, Bluetooth & AJAZZ HID okuyucu |
| **macOS** | Masaüstü uygulaması, `pmset` ve Bluetooth pil okuyucu |
| **iOS & iPadOS** | Mobil uygulama ve bulut senkronizasyonu |
| **Android** | Mobil uygulama ve ana ekran widget'ı |
| **Web / PWA** | Tarayıcıdan erişilebilen duyarlı arayüz |

---

## Geri Bildirim & İletişim

- Hata bildirimi veya özellik önerisi için bu depodaki **[Issues](https://github.com/motorhan/battery-center/issues)** sekmesini kullanabilirsiniz.
- Derlenmiş kurulum paketleri yayınlandığında **[Releases](https://github.com/motorhan/battery-center/releases)** bölümünde paylaşılacaktır.

---

## Lisans ve Telif Hakkı

Copyright © 2026 Orhan Ünal. Tüm hakları saklıdır.  
Bu proje kapalı kaynaklıdır; yazılımın veya bileşenlerinin izinsiz kopyalanması, dağıtılması veya tersine mühendisliğe tabi tutulması yasaktır. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
