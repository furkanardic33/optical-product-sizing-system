# Optical Product Sizing and Classification System

**Optik Ürün Boyutlandırma ve Sınıflandırma Sistemi**

Bu proje, Atılım Üniversitesi Bilgisayar Mühendisliği **Sayısal Sistemler (Digital Systems)** dersi kapsamında 4 kişilik ekip çalışmasıyla geliştirilmiştir. Sistem, herhangi bir **mikrodenetleyici kullanılmadan** tamamen ayrık sayısal mantık entegreleriyle (discrete digital logic ICs) breadboard üzerinde tasarlanmış ve test edilmiştir.

## Proje Özeti

Konveyör hattından geçen ürünlerin boyutları optik olarak ölçülür, kullanıcı tarafından belirlenen referans eşik değerleriyle donanımsal olarak karşılaştırılır, toplam/sınıf bazlı sayım 7-segment göstergelerde takip edilir ve ürün uygun mekanik sınıflandırma hattına yönlendirilir.

## Sistem Mimarisi ve Veri Akışı

```text
[IR Sensör] ──> [555 Timer (Saat/Darbe)] ──> [74HC161 Sayıcı] ──> [74HC373 Mandal]
                                                                          │
                                                                          ▼
[Servo Motor] <── [CD4066 Analog Anahtar] <── [74HC85 Karşılaştırıcı] <── [DIP Switch (Eşik)]
                                                          │
                                                          ▼
                                               [CD4026 7-Segment Sayıcı]
```

## Kullanılan Donanım ve Entegreler

| Modül / Entegre | Sistemdeki Görevi |
| :--- | :--- |
| **IR Sensör Modülü** | Ürün geçişini optik olarak algılama (trimpot ile ortam ışığına göre hassasiyet ayarı) |
| **555 Timer** | Geçiş süresiyle orantılı ölçüm için saat/darbe (clock/pulse) üretimi |
| **74HC161** | Algılama süresince gelen darbeleri sayarak ürün boyutunun ikili (binary) karşılığını elde etme |
| **74HC373** | Ölçülen boyut verisini karşılaştırma aşaması boyunca kararlı tutma (latch) |
| **DIP Switch** | Referans boyut eşik değerlerinin donanımsal olarak ayarlanması |
| **74HC85** | Ölçülen değer ile referans eşiklerin büyüklük karşılaştırması |
| **CD4026** | Sınıflandırılan ürün sayısının 7-segment ekranlarda sürülmesi ve görüntülenmesi |
| **CD4066** | Karşılaştırma sonucuna göre kontrol/yönlendirme sinyalinin anahtarlanması |
| **Servo Motor** | Ürünün ilgili sınıflandırma bölümüne mekanik olarak yönlendirilmesi |

## Öne Çıkan Mühendislik Kazanımları

- **Mikrodenetleyicisiz Deterministik Tasarım:** Yazılım katmanı olmadan yalnızca senkron/asenkron sayısal lojik ile gerçek zamanlı ölçüm ve karar mekanizması kuruldu.
- **Saha / Sensör Hata Ayıklama:** IR sensörün sürekli tetiklenme problemi trimpot hassasiyet kalibrasyonu ve siyah yüzey kızılötesi soğurma testiyle izole edilerek giderildi.
- **Donanım Dokümantasyonu:** Sistem mimarisi, doğruluk mantığı ve test sonuçları **IEEE formatında** teknik proje raporu olarak belgelendi.

## Depo İçeriği

- `docs/` — IEEE formatında hazırlanmış teknik proje raporu (PDF)
- `media/` — Breadboard kurulumu, devre görselleri ve test kayıtları

## Geliştirici

- **Furkan Ardıç** — Atılım Üniversitesi, Bilgisayar Mühendisliği (3. Sınıf)
