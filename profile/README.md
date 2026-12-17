# Alpagut-UAV

**Alpagut-UAV**, TEKNOFEST Sabit Kanat Otonom İHA kategorisinde yarışan bir geliştirme takımıdır. Uçuş kontrol algoritmaları, otonom görev sistemleri ve gerçek uçuş öncesi doğrulama için yüksek doğruluklu simülasyon altyapıları geliştiriyoruz.

## 🚀 Aktif Proje Durumu

Şu anda aktif olarak iki ana aşama üzerinde çalışıyoruz:
1. **Fiziksel İHA Üretimi:** Sabit kanatlı insansız hava aracımızın mekanik ve donanımsal entegrasyonu devam ediyor.
2. **Simülasyon ve Yazılım Doğrulama:** Otonom uçuş ve görev kodlarını gerçek uçuş öncesinde güvenle test etmek amacıyla geliştirdiğimiz 6-DoF SIL / HIL uçuş simülatörünü kullanıyoruz.

## 👥 Takım Üyeleri

- [Arda Sezerer](https://github.com/Arda-Sezerer)
- [Ahmet Berat Koçyiğit](https://github.com/AhmetBeratKocyigit)
- [Ömer Faruk Ayvaz](https://github.com/OmerFarukAYVAZ)
- [Ahmet Turan Demirbaş](https://github.com/TuranDD)

---

## 🛩️ TEKNOFEST Sabit Kanat İHA — 6-DoF SIL / HIL Uçuş Simülatörü

TEKNOFEST Sabit Kanat / Gençler İHA takımlarının uçuş kontrol ve otonom görev kodlarını gerçek uçuş öncesinde güvenle test edebilmesi için geliştirilmiş, Unity gerektirmeyen **200+ Hz 6-DoF sabit kanat simülasyon platformu**.

Tarayıcı içinde çalışan Tinkercad tarzı bölünmüş arayüzü sayesinde solda gerçek zamanlı 3B WebGL uçuş sahnesini izlerken sağdaki editörde Python uçuş kodunuzu düzenleyip tek tıkla uçağı uçurabilir; dilerseniz harici Python (UDP / MAVLink) veya USB üzerinden bağlı fiziksel uçuş kartınızı (HIL / `COMx`) bağlayabilirsiniz.

> İlgili depo: **[Alpagut-UAV/alpagut-uav-sim](https://github.com/Alpagut-UAV/alpagut-uav-sim)**

### Öne Çıkan Özellikler

#### Tinkercad Tarzı Bölünmüş Arayüz (`sim-app/`)
- **Üst Çubuk:** 4 doğrudan kontrol modu (`Otonom (Python)`, `Manuel Kumanda`, `Harici UDP`, `USB Kart`), 6 adet tek tık hazır TEKNOFEST senaryosu (`Pistten Kalkış & Pilon Sekiz`, `Hedefe Yük Atışı (Görev 2)`, `Rüzgarlı & Türbülanslı Test`, `Gece Uçuşu`, `Kendin Uçur (Manuel)`, `Çakılma & Kurtarma Testi`), `</> Kod` paneli aç/kapat ve `? Yardım` rehberi.
- **3B WebGL Dünya (`world3d.js`):** 160×160 arazi, asfalt pist ve yaklaşma ışıkları, göl/su yansıması, dönen radar, rüzgar yönüne/hızına tepki veren rüzgar tulumu, TEKNOFEST çadırları, pilonlar, kırmızı/mavi bırakma hedefleri ve 4 atmosfer modu (`Öğle`, `Gün Batımı`, `Sisli`, `Gece`).
- **60+ FPS Akıcı Animasyon:** Gürültüsüz görsel durum (`truth`) ile sensör gürültüsü (`telemetry`) ayrımı, ~60 Hz hafif SSE akışı, istemci tarafı 32 ms Snapshot Interpolation Buffer ve FPS'ten bağımsız üstel yaylı takip kamerası.
- **Aşağı Kaydırılabilir Detay Paneli:** Canlı telemetri KPI'ları, 4 kanallı canlı grafik, rüzgar hızı/yönü, Dryden türbülans şiddeti, haberleşme gecikmesi (ms), sensör gürültüsü anahtarı, tam boy PFD/EFIS yapay ufuk ve tıklanarak rota noktası eklenebilen 2B topografik görev haritası.

#### 200+ Hz 6-DoF Doğrusal Olmayan Fizik Motoru (`flight_dynamics.mjs`)
- Kuaterniyon tabanlı RK4 integrasyonu, doğrusal olmayan stall karışımı (Beard & McLain), indüklenmiş sürükleme, ters sapma (adverse yaw), yer etkisi, servo gecikme/hız sınırı, 4S/6S LiPo voltaj düşümü ve balistik faydalı yük bırakma.
- Her 5 ms alt adımda 3B kanat ucu / burun / zemin / su / aşırı G ve `VNE` çarpışma kontrolü; çakılma anında anında kırmızı uyarı, 3B patlama/duman efekti, Seri Monitöre detaylı kırım raporu ve başlangıç noktasında otomatik yeniden başlatma.

#### 4 Çalışma Modu
- **Otonom (Python Editör):** Tarayıcıdaki Python kontrol kodunu (`ucus_kontrol(s, dt)`) doğrudan simülasyonda çalıştırma ve `.py` olarak indirme.
- **Manuel Kumanda:** 3B sahne üzerindeki sanal joystick veya `WASD` / yön tuşları (`Q/E` rudder, `Shift/Ctrl` gaz) ile doğrudan uçuş.
- **Harici UDP (SIL):** Harici Python / `pymavlink` istemcisi ile `127.0.0.1:9000` (TX) ve `127.0.0.1:9001` (RX) üzerinden CRC-16 korumalı ikili protokol haberleşmesi.
- **USB Kart (HIL):** Chrome/Edge Web Serial API (`COMx`) veya `unity-bridge/` üzerinden STM32, ESP32, Teensy ya da Pixhawk kartlarıyla gerçek zamanlı test.

### Klasör Yapısı

```text
fixed-wing-uav-sim/
├── sim-app/                  # Bağımsız 6-DoF WebGL + Node.js Simülatörü (sıfır dış bağımlılık)
│   ├── server.mjs            # HTTP/SSE sunucusu + UDP SIL köprüsü (TX:9000 / RX:9001)
│   ├── flight_dynamics.mjs   # 200+ Hz RK4 kuaterniyon 6-DoF fizik ve çarpışma motoru
│   ├── py_runner.mjs         # Yerleşik Python uçuş kodu çalıştırıcısı ve hazır presetler
│   ├── protocol.mjs          # BinaryFrameCodec (CRC-16/CCITT-FALSE)
│   ├── test_protocol.mjs     # Otomatik 6-DoF fizik, Python, çakılma ve UDP test paketi
│   └── public/
│       ├── index.html        # Tinkercad tarzı arayüz, PFD, topografik harita ve sanal kumanda
│       └── world3d.js        # Sıfır-CDN WebGL + GLSL 3B dünya ve İHA render motoru
├── python-client/            # Harici Python SIL / MAVLink / HIL emülatör istemcileri
│   ├── sil_autopilot_client.py
│   ├── pymavlink_client_example.py
│   ├── hil_serial_emulator.py
│   ├── controllers.py
│   ├── protocol.py
│   └── mock_unity_sim.py
└── unity-bridge/             # İsteğe bağlı Unity (C#) projeleri için UDP/Serial köprüsü
    ├── Core/
    ├── Protocol/
    ├── Runtime/
    └── Transport/
