# My Dog — Akıllı Robot Köpek

ESP32 tabanlı gömülü donanım ile Flutter tabanlı mobil uygulamayı kablosuz olarak haberleştirerek, sesli komutları anlamlandıran ve robot köpek üzerinde davranışsal hareketlere dönüştüren robotik projesi.

## Proje Amacı

Bu projenin temel amacı, robot köpek üzerindeki **ESP32** kartı ile bir **mobil uygulama** arasında **Bluetooth** veya **Wi-Fi** üzerinden çift yönlü iletişim kurmaktır:

1. Donanım üzerinden alınan ses/komut verileri kablosuz protokol (Bluetooth veya Wi-Fi) aracılığıyla telefona iletilir.
2. Mobil uygulama, gelen ses verilerini işleyerek komutları anlamlandırır.
3. Anlamlandırılan komutlar tekrar ESP32'ye gönderilerek robot köpeğin servo motorları ve ses modülü aracılığıyla davranışsal tepkilere dönüştürülür.

## Donanım ve Malzeme Listesi

| Malzeme | Adet | Kullanım Amacı |
| --- | :---: | --- |
| **ESP32 Dev Module** | 1 | Ana kontrolcü ve kablosuz haberleşme *(Wi-Fi + Bluetooth)* |
| **INMP441 I2S Dijital Mikrofon** | 1 | Sesli komutların dijital (I2S) olarak yakalanması |
| **MG90S Servo Motor (180°)** | 4 | Robot köpeğin bacak/hareket eklemleri |
| **DFPlayer Mini (Mini MP3 Ses Modülü)** | 1 | MicroSD üzerinden çoklu ses efekti / tepki sesi oynatma (UART) |
| **MicroSD Kart (≤ 32 GB, FAT32)** | 1 | DFPlayer Mini için MP3/WAV ses dosyalarının depolanması |
| **8Ω 1W 32mm Mini Hoparlör** | 1 | DFPlayer Mini çıkışı üzerinden sesli geri bildirim / havlama |
| **Lityum-İyon (Li-Ion) Pil** | 1+ | Daha stabil ve güvenilir güç beslemesi |
| **MT3608 Boost Converter** | 1 | Pil gerilimini devre ve servolar için 5V seviyesine yükseltme |
| **TP4056 Şarj Modülü** | 1 | Lityum-iyon pilin güvenli şarj edilmesi |
| **1kΩ Direnç & 470µF–1000µF Kondansatör** | 1+ | DFPlayer RX hattında parazit önleme ve 5V güç hattında kararlılık |
| **Robot Gövde Malzemeleri** | — | Şasi ve mekanik montaj parçaları |

## Devre Şeması ve Kablolama

![My Dog Devre Şeması](docs/devre-semasi.png)

### ESP32 Dev Module Pin Bağlantı Tablosu

| Bileşen | Bileşen Pini | Bağlantı / ESP32 Pini | Not |
| :--- | :--- | :--- | :--- |
| **Servo 1** | Sinyal (Turuncu/Sarı) | `GPIO 18` | Güç: MT3608 `VOUT+ (5V)` ve ortak `GND` |
| **Servo 2** | Sinyal | `GPIO 19` | Güç: MT3608 `VOUT+ (5V)` ve ortak `GND` |
| **Servo 3** | Sinyal | `GPIO 21` | Güç: MT3608 `VOUT+ (5V)` ve ortak `GND` |
| **Servo 4** | Sinyal | `GPIO 22` | Güç: MT3608 `VOUT+ (5V)` ve ortak `GND` |
| **DFPlayer Mini** | `TX` | `GPIO 16` (RX2) | Doğrudan bağlanır |
| **DFPlayer Mini** | `RX` | `GPIO 17` (TX2) | Araya **1kΩ direnç** koyulur |
| **DFPlayer Mini** | `VCC` / `GND` | MT3608 `VOUT+ (5V)` / `GND` | Ortak toprak hattına bağlanır |
| **8Ω 1W Hoparlör** | 1. Uç / 2. Uç | DFPlayer Mini `SPK_1` (6. pin) / `SPK_2` (8. pin) | Doğrudan bağlanır; **`GND`'ye bağlanmaz** |
| **INMP441 Mikrofon** | `VDD` | ESP32 `3V3` | **Kesinlikle 3.3V** (5V yakar) |
| **INMP441 Mikrofon** | `GND` ve `L/R` | `GND` | İkisi de ortak `GND`'ye |
| **INMP441 Mikrofon** | `SCK` | `GPIO 26` | I2S saat sinyali |
| **INMP441 Mikrofon** | `WS` | `GPIO 25` | I2S kelime seçimi |
| **INMP441 Mikrofon** | `SD` | `GPIO 34` | Sadece giriş (input-only) pini |
| **Güç Hattı (TP4056 → MT3608)** | TP4056 `B+` / `B-` | Li-Ion Pil `+` / `-` | Pil şarj ve koruma bağlantısı |
| **Güç Hattı (TP4056 → MT3608)** | TP4056 `OUT+` / `OUT-` | MT3608 `VIN+` / `VIN-` | 3.7V pil gerilimi yükseltici girişe |
| **Güç Hattı (MT3608 Çıkışı)** | MT3608 `VOUT+ (5V)` / `VOUT- (GND)` | Servolar, DFPlayer Mini ve ESP32 `5V (VIN)` | **Paralel dağıtım**; tüm `GND` hatları ortak |

> [!IMPORTANT]
> **Önemli Not — 5V Güç Dağıtımı:**  
> **5V gerektiren bileşenler (4× MG90S servo motor ve DFPlayer Mini) kesinlikle ESP32'nin `5V` çıkışından beslenmeyecektir; doğrudan MT3608'in `5V` çıkışından paralel olarak beslenir.**
>
> 1. **Akım sınırı ve kart güvenliği:** 4× MG90S servo anlık **1.5A–2.5A**, DFPlayer Mini ise **200–500 mA** çekebilir. ESP32'nin `5V` pini harici yüksek akımlı yük beslemek için tasarlanmamıştır (~500 mA USB/koruma diyodu ve ince PCB yolu sınırı). Yüksek akımın ESP32 içinden geçmesi kartın aşırı ısınmasına veya hasar görmesine yol açar.
> 2. **Voltaj çökmesi (Brownout) ve reset:** Yüksek akım ESP32 üzerinden çekildiğinde voltaj anlık düşerek ESP32'nin sürekli reset atmasına neden olur. Güç MT3608'den paralel dağıtıldığında motor akımı ESP32'nin içine girmez; ESP32, `5V (VIN)` pininden yalnızca kendi ihtiyacı olan akımı (~0.2A) çeker.
> 3. **Kararlılık ve USB uyarısı:** Anlık voltaj düşüşlerini sönümlemek için MT3608 `5V`–`GND` arasına **470µF–1000µF** kondansatör eklenir. Ayrıca bilgisayardan USB ile kod yüklerken iki 5V kaynağının çakışmaması için pil/MT3608 gücü kesilmelidir.

## Yazılım Mimarisi

- **Gömülü Sistem (Firmware):** PlatformIO üzerinde Arduino framework kullanılarak geliştirilmektedir (`board = esp32dev`, `platform = espressif32`).
- **Mobil Uygulama:** **Flutter** ile geliştirilmesi planlanmaktadır. Sistemle haberleşme için öncelikli olarak **Bluetooth** protokolünün kullanılması hedeflenmektedir.

## Kurulum ve Derleme (PlatformIO)

Projeyi derlemek ve ESP32 kartına yüklemek için [PlatformIO](https://platformio.org/) kurulu olmalıdır:

```bash
# Projeyi derle
pio run

# ESP32 kartına yükle
pio run --target upload

# Seri monitörü aç
pio device monitor
```

## Proje Yapısı

```text
my-dog/
├── docs/             # Devre şeması ve görsel dokümanlar
├── include/          # Başlık (header) dosyaları
├── lib/              # Projeye özel kütüphaneler
├── src/              # Ana gömülü yazılım kaynak kodları (main.cpp)
├── test/             # Test dosyaları
├── platformio.ini    # PlatformIO kart ve ortam yapılandırması
└── readme.md         # Proje dokümantasyonu
```

## Proje Durumu

- [x] PlatformIO ESP32 proje iskeleti oluşturuldu
- [x] Temel donanım listesi ve sistem fikri belirlendi
- [x] Devre şeması ve güç dağıtımı tasarımı
- [ ] ESP32 servo motor ve ses modülü kontrol kodları
- [ ] Flutter mobil uygulama ve Bluetooth/Wi-Fi haberleşmesi
