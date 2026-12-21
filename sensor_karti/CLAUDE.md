# Sensör + Akü Ölçüm Kartları — Proje Özeti

Konum: `meb robot esp32u/sensor_karti/`

Bu dosya claude.ai'deki sohbetin özetidir. Claude Code'da bu klasörü açıp "CLAUDE.md'yi oku" diyerek devam edilebilir.

## Donanım

- **ESP32 geliştirme kartı**: DC jak (6.5–16V), USB, 5V ve 3V pinleri, JUMP jumper'ı (VCC pin sıraları için 3V/5V seçer — **3V konumunda kalacak**, enkoderler 3.3V ile çalışıyor). Pin sıraları: sarı = sinyal (S), kırmızı = VCC, siyah = GND.
- **Besleme**: 12V akü. ESP32 ve sensör aynı aküden besleniyor (ortak GND).
- **Sensör**: Lanbao **PR18TS-BC40DPR** — M18, yansımalı (diffuse) fotoelektrik, 40 cm, 10–30V DC, **PNP, NO+NC**.
  - Kahverengi: +12V · Mavi: 0V · Siyah: NO çıkış (cisim varken 12V) · Beyaz: NC çıkış (ters, kullanılmıyor, izole edilecek)
- **TPS630702 dev board** (TI buck-boost, giriş 2–16V, çıkış 3.3V/5V seçmeli, 2A): Sensör sinyali için **uygun değil** (açılış/kapanış gecikmesi, giriş kondansatörü sensörü zorlar). ESP32'yi 5V pininden beslemek için kullanılabilir.

## ESP32 bağlantısı

- Sensör sinyali → **GPIO 15** (robot_web kodunda `SENSOR_PIN`, `INPUT_PULLUP`). Cisim varken **LOW**. Kartta J3 vidasının adı "P27" kaldı ama **GPIO 27 robot_web'de ön-sol enkoder (FL ENC_A)**; sensör kablosu G15'e takılır (2026-12-20; önce G5 idi). Kodda `sensorSees()`, Sürücü İstasyonu Panel > "Şişe sensörü".
- ESP32 pinlerine en fazla 3.3V (mutlak sınır 3.6V). 12V asla doğrudan pine gelmeyecek.

```cpp
const int SENSOR = 27;
void setup() { pinMode(SENSOR, INPUT_PULLUP); Serial.begin(115200); }
void loop() {
  Serial.println(digitalRead(SENSOR) == LOW ? "CISIM VAR" : "bos");
  delay(100);
}
```

## Kart 1 — Sensör Optokuplör Koruma Kartı

- Proteus 8 projesi: `Sensor_Optokuplor_Koruma.pdsprj` (bu klasörde; kopyaları masaüstünde ve `C:\Users\Public\Documents\`)
- Baskı PDF'i: `Sensor_Optokuplor_Koruma.PDF` (bu klasörde)
- ~68 × 62 mm, tek katlı (alt bakır), **T100 yollar (2.54 mm)**; PC817'ye giden 4 yol T60 (1.52 mm) — PC817 pinleri 2.54 mm aralıklı, T100 yan yana iki pine sığmıyor. **Pedler büyük:** klemens/diyot/direnç/PTC 4.06 mm yuvarlak (projede stil adı hâlâ C-100-60 ama çapı 160th yapıldı), PC817 2.03 mm yuvarlak (STDDIL stili 80th × 80th, Rounded, yarıçap 39th — 2.54 mm pin aralığında sığan en büyük yuvarlak; 2026-12-11). Boşluklar 0.5 mm (20th). 2026-12-10: pedler büyütüldü, kart büyütüldü, D2 ve PC817 180° çevrildi, PC817 yolları elle çizildi, gerisi otomatik; eski T25/T40/T60 halleri git geçmişinde.
- Devre:
  ```
  Akü +12V ──[PTC 0.5A]──[1N5819]──┬──[TVS P6KE22A]── 0V
                                    ├──► J4 (+) → ESP32 DC jak
                                    └──► Sensör kahverengi
  Sensör siyah ──[2.2k]── PC817 pin1 ; PC817 pin2 ── 0V
  PC817 pin4 ── ESP32 P27 (INPUT_PULLUP) ; PC817 pin3 ── ESP32 GND
  ```
- Klemensler (üstten bakınca, soldan sağa):
  - J1 (üst sol): 1 akü + · 2 akü −
  - J4 (üst sağ): 1 ESP32 DC jak + · 2 −
  - J2 (alt sol): 1 kahverengi · 2 mavi · 3 siyah
  - J3 (alt sağ): **sol vida GND, sağ vida P27** (2026-12-10 T100 çiziminde yer değişti; pin numarası: sağ = J3-1 P27, sol = J3-2 GND)
- Proteus kütüphanesinde olmadığı için şemada D1 = 1N4007 (karta 1N5819 takılacak), D2 = 1N4744A sembolü (karta P6KE22A takılacak, DO-41, delik 1 mm — P6KE15A yerine seçildi: 14.4V şarjda iletmiyor, darbede ~31V sınırlıyor).
- Çıkarılan parçalar (kullanıcı istemedi): D3 1N4148, R2 10k, R3 1k, C1 100nF.

## Kart 2 — Akü Gerilim Ölçüm Kartı

- Proteus 8 projesi: `Aku_Gerilim_Olcum.pdsprj` (bu klasörde; kopyası masaüstünde, eski hali `C:\Users\makina\Documents\`)
- Baskı PDF'i: `Aku_Gerilim_Olcum.pdf` (bu klasörde)
- ~24 × 30 mm, tek katlı, **T100 yollar (2.54 mm), 4.06 mm yuvarlak pedler** (sensör kartıyla aynı ölçüler; stil adı hâlâ C-100-60, çapı 160th yapıldı, 2026-12-11). Boşluklar 0.5 mm (20th). Kart boyutu değişmedi, sığdı.
- Devre: Akü + ── R1 100k ──┬── R2 22k ── GND ; C1 100nF ölçüm noktası–GND ; ölçüm noktası → ESP32 **G34** (≈2.16V @ 12V).
- C1 kılıfı büyük pedler yüzünden **CAP20** (5.08 mm) yapıldı.
- Klemensler: J1 = sol akü +, sağ akü − · J2 = sol GND, sağ G34.

## Baskı notları

- Yazıcı ölçeği %100 / gerçek boyut. Aynalama gerekmiyor (alt katman normal yönde basılınca ütüleyince doğru çıkıyor).
- Delikler: direnç/PC817 0.8 mm, klemens/diyot 1–1.2 mm, C-100-60 pedler 1.2–1.5 mm.

## Değerlendirilen alternatifler (optokuplör yerine)

- 2N3904/BC547 + 10k (baz direnci) — kollektör P27'ye, emiter GND'ye. Hızlı test için iyi.
- Bölücü 10k/3.3k + 3.3V zener — basit ama akü 14V'ta sınıra yakın.
- NPN sensör (PR18TS-BC40DNR) — siyah kablo doğrudan P27'ye (`INPUT_PULLUP`).
- Regülatör — önerilmedi.
