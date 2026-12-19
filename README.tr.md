# Sesimi Duyan Var mı? - Enkaz Altı Hibrit Afet İletişim Sistemi

> **[Read in English / İngilizce README için tıklayın](README.md)**

![Aşama](https://img.shields.io/badge/Aşama-Android%20%26%20ESP32%20Doğrulama-blue)
![Çekirdek Kod](https://img.shields.io/badge/Çekirdek%20Kod-Özel%20Ar--Ge-lightgrey)
![Platform](https://img.shields.io/badge/v1%20Platformları-Android%20%7C%20ESP32%20%7C%20LoRa%20Sub--GHz-teal)
![iOS Durumu](https://img.shields.io/badge/iOS-v1%20Sonrasına%20Ertelendi-orange)
![Lisans](https://img.shields.io/badge/Dokümanlar-CC--BY--4.0-green)

**Fountain kodlamalı BLE acil durum sinyallemesi**, **ESP32 tabanlı bina röle kutuları (BLE + Sub-GHz LoRa)** ve **kimlik doğrulamalı kurtarma düzlemini** birleştiren çevrimdışı, afete dayanıklı enkaz altı iletişim sisteminin deneysel ölçüm ve teknik vitrin deposudur.

*Kapsam ve kaynak kodu notu:* **v1 sürümü Android ve ESP32 tabanlı röle donanımını hedefler.** iOS uygulama geliştirme ve iOS arka plan deneyleri v1 için durdurulmuştur; tamamlanan **iOS E1** ön plan testi (`iPhone 13 mini`) çapraz platform referansı olarak arşivlenmiştir. Üretim mobil uygulamaları ve gömülü yazılımlar aktif Ar-Ge sürecinde özel bir depoda tutulmakta; anonimleştirilmiş veri setleri, simülasyon önizlemeleri ve deney raporları burada paylaşılmaktadır.

---

## 1. Motivasyon

- **Altyapı çöküşü ile altın saatlerin çakışması:** 2023 Kahramanmaraş depremlerinde 8.900 baz istasyonunun 2.451'i (%28) devre dışı kalmış, yedek güç kaynakları yalnızca 3–4 saat dayanabilmiştir; bu süre ezilme sendromu (crush syndrome) ve enkaz altı hayatta kalma açısından kritik ilk 6–8 saatle doğrudan örtüşmektedir (SBB, 2023; Kılıç vd., 2025).
- **Mevcut acil durum araçlarındaki boşluklar:** Uydu SOS çözümleri açık gökyüzü görüşü ve manuel yönlendirme gerektirir; AML/ELS çalışan hücresel şebekeye bağımlıdır; tüketici BLE ağları (Find My / Find Hub) kurtarma ekiplerine kapalıdır ve internete bağlı sivil rölelere dayanır.
- **Bilinçli-öncelikli + pasif destekli yaklaşım:** Afetzedenin Android cihazından manuel SOS yayını, yakında röle kutusu olsun ya da olmasın çalışan garanti edilmiş ana iletim yoludur; isteğe bağlı pasif tarama uyanması ve geniş Sub-GHz menzili sunan ESP32 röle kutuları bu ana yolu destekler.

---

## 2. Sistem Şeması

<!-- SYSTEM_DIAGRAM:START -->
<!-- TODO: Sistem mimari diyagram görselini (ör. ![Sistem Şeması](assets/media/system_diagram.png)) veya Mermaid şemasını buraya elle ekleyin. -->
*Sistem şeması buraya eklenecektir.*
<!-- SYSTEM_DIAGRAM:END -->

---

## 3. Güvenlik, Şifreleme ve Kodlama Özeti

Sistem, saha donanımında afetzede verisini açığa çıkarmadan yüksek paket kaybına dayanabilmek için **uçtan uca şifreleme** ile **fountain kodlamasını** birbirinden ayırır:

- **Uçtan Uca Kimlik Doğrulamalı Şifreleme (`ChaCha20-Poly1305`):** Afetzede verisi telefonda standart 16 baytlık Poly1305 etiketi, başlık alanlarının ilişkili veri (AAD) olarak bağlanması ve her iletimde benzersiz nonce ile şifrelenir. Sahadaki ESP32 röle kutuları şifre çözme anahtarı tutmaz; kodlanmış sembolleri kişisel verileri okumadan aktarır.
- **Açık Test Profili (`PassThrough`):** Kontrollü testlerde radyo ve kodek davranışını ayrıştırmak için AEAD modunun yanında şifresiz laboratuvar modu desteklenir.
- **Fountain Kodlaması (`RLNC GF(2)` vs. `Carousel`):** Şifrelenmiş bloklar sabit 16 baytlık sembollere bölünerek BLE üzerinden yayınlanır ve Sub-GHz LoRa üzerinden aktarılır. GF(2) üzerindeki rastgele doğrusal birleşimler, her paketin sırayla ulaşmasını gerektirmeden yüksek kayıpta tam kurtarma sağlar.
- **Opsiyonel Bağlantı Katmanı Koruması (ESP32):** ESP32 üzerindeki donanımsal AES hızlandırıcısı, uçtan uca yük şifrelemesini değiştirmeden LoRa bağlantı katmanında hafif çerçeve bütünlüğü için bağımsız olarak kullanılabilir.

---

## 4. ESP32 Donanımı ve Wokwi Simülasyonu

> **Kolay düzenleme:** Simülasyon görsellerini `assets/wokwi-sim/` klasörüne, prototip/saha fotoğraflarını `assets/hardware/` klasörüne ekledikten sonra aşağıdaki yorum satırlarını açmanız veya yeni satır eklemeniz yeterlidir.

<!-- WOKWI:START -->
### Wokwi Simülasyonu (`ESP32` Röle Kutusu)

| Öğe | Detay |
|---|---|
| **MCU / Radyo Hedefi** | ESP32 (BLE + Sub-GHz LoRa modülü) |
| **Wokwi Proje Bağlantısı** | `⏳ Eklenecek` |
| **Simüle Edilen Kapsam** | Devre bağlantıları, sensör/tetikleme akışı, seri monitör çıktıları |

<!-- Dosyalar assets/wokwi-sim/ klasörüne eklendiğinde yorumu kaldırın:
![Wokwi Devresi](assets/wokwi-sim/circuit.png)
![Wokwi Seri Monitör](assets/wokwi-sim/serial_monitor.png)
-->
<!-- WOKWI:END -->

<!-- HARDWARE:START -->
### Fiziksel Prototip ve Saha Donanımı

| Bileşen | Teknik Özellik / Durum |
|---|---|
| **Denetleyici** | ESP32 (`⏳ Prototip aşamasında`) |
| **Sub-GHz Alıcı-Verici** | LoRa 868/869 MHz (`⏳ Prototip aşamasında`) |
| **Güç ve Muhafaza** | `⏳ Belgelenecek` |

<!-- Fotoğraflar assets/hardware/ klasörüne eklendiğinde yorumu kaldırın:
![ESP32 Prototipi](assets/hardware/prototype_v1.jpg)
![Saha Test Düzeneği](assets/hardware/field_test.jpg)
-->
<!-- HARDWARE:END -->

---

## 5. Doğrulama Matrisi

<!-- AUTO:STATUS_MATRIX_TR:START -->
### İzlek A: Android v1 Protokol, OS ve BLE Testleri (`T0`–`T7`)

| Kod | Deney | Durum | Temel Bulgu |
|---|---|---|---|
| **T0** | Çekirdek paket formatı, AEAD ve GF(2) birim testleri (`ProtocolGoldenVectorTest`) | ✅ Tamamlandı | 3/3 JUnit testi geçti (altın vektör, %25 kayıpta $K=4$ ChaCha20-Poly1305 + AAD kurcalama reddi, bayat GNSS bayrağı, `ACK`) |
| **T1** | İzin varyantları (`.loc` vs. `.noloc`) ve OS sağlık kontrolü | 🔄 Kısmi | Pasif tarama kaydı (`ARM_OK` / `DISARM_OK`) doğrulandı; tam varyant kıyaslaması bekleniyor |
| **T2** | Kayıp altında kodek ve şifreleme A/B testi (`InMemoryMockBox`, 161 deneme) | ✅ Tamamlandı | %0–20 kayıpta %100 çözümleme; %50–70 kayıpta AEAD ($K=4$) modunda `RLNC_GF2`, `Carousel`'in **2 katı** başarıya ulaştı (**%50 vs. %25**); net CPU 2.6–4.8 ms |
| **T3** | Android ön plan vs. kilitli ekran BLE UUID yayını | ✅ Tamamlandı (1 koşu) | Kilitli ekranda yayın kesintisiz sürdü (**1.17 → 1.11 paket/sn**, -60.1 dBm); döndürme döngüsü yarış hatası tespit edilip giderildi |
| **T4** | Radyo stratejisi ve bağlantı taraması (`Multi-Set` vs. `Single-Set`, aralık, TX gücü, mesafe, Coded PHY) | 🔄 Devam Ediyor (2 koşu) | Donanım **8 paralel seti** sürdürdü; $K=4$ ChaCha20 **446 ms** ve **820 ms** içinde çözüldü (7.6–8.6 paket/sn); `Single-Set` ve mesafe testleri bekleniyor |
| **T5** | Görev döngüsü (`patlama/uyku`) ve pil dayanım testi | ⏳ Bekliyor | — |
| **T6** | Durum geçişleri (`SAFE`, triyaj) ve kilitli yeniden başlatma kurtarması | ⏳ Bekliyor | — |
| **T7** | Farklı OEM'lerde pasif uyanma ve gerçek BLE GATT aktarımı | ⏳ Planlandı | İkinci Android cihaz veya ESP32/PC GATT simülatörü gerektirir |

### İzlek B: ESP32 Kutu, Sub-GHz LoRa ve Güvenlik (`E7`–`E12`)

| Kod | Deney | Durum | Temel Bulgu |
|---|---|---|---|
| **E7** | Telefon → ESP32 Kutu 0/1/2 beton döşeme arası BLE bağlantı bütçesi | ⏳ Planlandı | — |
| **E8** | Sub-GHz Kutu ↔ Kutu ve Kutu → Kurtarıcı enkaz SF taraması | ⏳ Planlandı | — |
| **E9** | Havadan GF(2) fountain vs. simülasyon (patlamalı kayıp) | ⏳ Planlandı | — |
| **E10** | Çok günlük ESP32 kutu batarya ve güç profili testi | ⏳ Planlandı | — |
| **E11** | Regülasyon ön taraması (868/869 MHz ISM görev döngüsü ve güç uyumu) | ⏳ Planlandı | — |
| **E12** | Güvenlik fuzzing, replay, kirletme ve sahtecilik testleri | ⏳ Planlandı | — |

### İzlek C: Arşivlenen iOS Referansı (`E1` — v1 Sonrasına Ertelendi)

| Kod | Deney | Durum | Temel Bulgu |
|---|---|---|---|
| **E1** | iOS ön plan UUID yayını vs. ritim (`iPhone 13 mini / iOS 26.3`) | ✅ Arşiv Referans (3 koşu) | 1 m açık alan: 250 ms ideal (**%86.2 RX**, **%97.4 çözüm**, **952 ms** medyan); 350 ms **%100 çözüm** |
| **E2–E4, E6** | iOS arka plan BLE ve iBeacon deneyleri | ⏸️ Durduruldu (v1 Sonrası) | v1 odağı Android + ESP32 donanımına alındığı için askıda |
<!-- AUTO:STATUS_MATRIX_TR:END -->

---

## 6. Deneysel Sonuçlar

> **Modüler yapı:** Her deney kendi `<!-- EXP:<ID>:START/END -->` bloğu içindedir; yeni koşular çevre bölümlere dokunmadan bağımsızca eklenip çıkarılabilir.

<!-- AUTO:RESULTS_TR:START -->

<!-- EXP:T2_MOCK_AB:START -->
### T2: Çekirdek Kodek ve Şifreleme A/B Testi (`InMemoryMockBox`, 161 Deneme)

*Düzenek:* Tek Android cihaz (`EnkazTest`), bağımsız Bernoulli silinme kanalı ($p \in \{\%0, \%20, \%50, \%70\}$), `repairsPerRound = 8`, sabit `120 ms` yapay GATT gecikmesi.

| Kodek | Şifreleme ($K, N$) | $p = \%0$ | $p = \%20$ | $p = \%50$ | $p = \%70$ | Yüksek Kayıp Toplamı ($\%50+\%70$) | Ort. Toplam / Net CPU |
|---|---|---|---|---|---|---|---|
| `RLNC_GF2` | `PassThrough` ($K=2, N=10$) | 10/10 (%100) | 10/10 (%100) | 9/10 (%90) | 7/10 (%70) | 16/20 (**%80.0**) | 124.8 ms / ~4.8 ms |
| `CAROUSEL` | `PassThrough` ($K=2, N=10$) | 11/11 (%100) | 10/10 (%100) | 8/10 (%80) | 7/10 (%70) | 15/20 (**%75.0**) | 122.6 ms / ~2.6 ms |
| `RLNC_GF2` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (%100) | 10/10 (%100) | 8/10 (%80) | 2/10 (%20) | 10/20 (**%50.0**) | 124.8 ms / ~4.8 ms |
| `CAROUSEL` | `ChaCha20-Poly1305` ($K=4, N=12$) | 10/10 (%100) | 10/10 (%100) | 4/10 (%40) | 1/10 (%10) | 5/20 (**%25.0**) | 122.9 ms / ~2.9 ms |

- **Özet:** 16 hücrenin tamamı 10.000 denemelik Monte Carlo teorik beklentisiyle $\pm 1.81\sigma$ aralığında örtüştü. Açık moddan ($K=2$) tam 16 bayt etiketli `ChaCha20-Poly1305` ($K=4$) moduna geçmek `< 0.3 ms` CPU yükü eklerken, `RLNC_GF2` %50–70 kayıp altında `Carousel`'in çözümleme başarısını ikiye katladı.
<!-- EXP:T2_MOCK_AB:END -->

---

<!-- EXP:T3_ANDROID_BG:START -->
### T3: Android Ön Plan vs. Kilitli Ekran BLE UUID Sürekliliği

*Düzenek:* 1 m açık görüş, Windows 11 `bleak` tarayıcısı, `Adv Interval = 160` (100 ms), sentetik `SID = A1B2C3`.

| Faz | Süre | `SYMBOL_UUID` RX | Ort. Hız | Ort. / Medyan RSSI | Medyan / Maks Boşluk |
|---|---|---|---|---|---|
| `foreground` | 49.5 sn | 58 | **1.17 paket/sn** | -60.4 / -59.0 dBm | 216 / 6.742 ms |
| `background_locked` | 81.3 sn | 90 | **1.11 paket/sn** (-%5.6) | -60.0 / -60.0 dBm | 228 / 9.636 ms |
| **Toplam** | **130.8 sn** | **148** | **1.13 paket/sn** | **-60.1 / -60.0 dBm** | **225 / 9.636 ms** |

- **Özet:** Ekran kilitleme BLE 128-bit UUID yayınını durdurmadı. Bu koşuda ayrıca sabit maskeye yol açan bir coroutine döndürme yarış hatası yakalanıp giderildi ve T4'te doğrulandı.
<!-- EXP:T3_ANDROID_BG:END -->

---

<!-- EXP:T4_ANDROID_RADIO:START -->
### T4: Android BLE Stratejisi ve Bağlantı Ölçümleri

*Düzenek:* 1 m açık görüş, `RLNC_GF2` + `ChaCha20-Poly1305` ($K=4$, `repairs=8`), `Adv Interval = 160` (100 ms), `TX = HIGH`.

| Koşu / Senaryo | Strateji ve Setler | Aralık | Alınan Paket | RX Hızı | Benzersiz Maske | Çözümleme Süresi | Ort. RSSI | Medyan / Maks Δt |
|---|---|---|---|---|---|---|---|---|
| `T4A_multiset_gen47` | `MULTI_SET_OFFLOAD` (`8/8`) | 86.2 sn | 739 | **8.57 paket/sn** | 10 | **446 ms** (9. paket) | -62.7 dBm | 106 / 1.378 ms |
| `T4A_multiset_gen48` | `MULTI_SET_OFFLOAD` (`8/8`) | 87.9 sn | 666 | **7.58 paket/sn** | 10 | **820 ms** (11. paket) | -58.8 dBm | 114 / 971 ms |
| `T4A_singleset_1m` | `SINGLE_SET_ROTATING` (`1/1`) | ⏳ Bekliyor | — | — | — | — | — | — |
| `T4B–T4D` | Aralık, mesafe/duvar ve Coded PHY taramaları | ⏳ Bekliyor | — | — | — | — | — | — |
<!-- EXP:T4_ANDROID_RADIO:END -->

---

<!-- EXP:E1_IOS_ARCHIVE:START -->
### Arşiv Referans — E1: iOS Ön Plan UUID Yayını (`iPhone 13 mini / iOS 26.3`)

![E1 Ritim Karşılaştırması](assets/charts/e1_cadence_comparison.png)

*Çapraz platform referansı olarak korunmaktadır; diğer iOS deneyleri v1 için durdurulmuştur.*

| Senaryo | Cihaz / OS | Mesafe | Engel | Ritim | TX / RX Benzersiz | RX Oranı | Paket/Sembol | Çözülen Akış | Medyan / p95 Çözüm | Ort. RSSI |
|---|---|---|---|---|---|---|---|---|---|---|
| `1m_open_200ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | yok | 200 ms | 404 / 307 | %76.0 | 3.29x | 43/48 (%89.6) | 877 / 1854 ms | -62.1 dBm |
| `1m_open_250ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | yok | 250 ms | 327 / 282 | %86.2 | 3.70x | 37/38 (%97.4) | 952 / 1824 ms | -59.8 dBm |
| `1m_open_350ms` | iPhone 13 mini / iOS 26.3 | 1.0 m | yok | 350 ms | - / 214 | - | 4.59x | 27/27 (%100.0) | 1184 / 1923 ms | -61.9 dBm |
<!-- EXP:E1_IOS_ARCHIVE:END -->

<!-- AUTO:RESULTS_TR:END -->

---

## 7. Depo Yapısı

```text
├── README.md                          # İngilizce proje vitrini
├── README.tr.md                       # Türkçe proje vitrini
├── LICENSE                            # Depo lisans koşulları
├── docs/
│   └── literature-and-alternatives.md # Hakemli kesinti verileri ve alternatifler
├── experiments/
│   ├── custom_status.json             # Doğrulama matrisi durum ayarları
│   ├── data/                          # Koşu bazlı anonimleştirilmiş CSV ve metadata.json
│   └── scripts/
│       └── sync_showcase.py           # Koşuları anonimleştirir, grafikleri ve README'leri günceller
└── assets/
    ├── charts/                        # Deney grafikleri
    ├── wokwi-sim/                     # Wokwi devre ve seri monitör ekran görüntüleri
    ├── hardware/                      # ESP32 prototip ve saha test fotoğrafları
    └── media/                         # Sistem şeması ve uygulama arayüz görüntüleri
```

### Tablo ve Grafikleri Yeniden Üretme

```bash
python experiments/scripts/sync_showcase.py --rebuild-only
```
