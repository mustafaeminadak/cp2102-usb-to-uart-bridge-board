# 🔌 CP2102-GMR Tabanlı USB to UART Dönüştürücü Kart Tasarımı (USB-UART Bridge Board)

![Topic: Hardware Design](https://img.shields.io/badge/Topic-Hardware_%26_PCB_Design-blue.svg)
![IC: CP2102-GMR](https://img.shields.io/badge/IC-Silicon_Labs_CP2102--GMR-green.svg)
![EDA: Altium Designer](https://img.shields.io/badge/EDA-Altium_Designer-orange.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Hazırlayan:** Mustafa Emin ADAK  

Bu proje; bilgisayarların USB arayüzü ile mikrodenetleyiciler (MCU), FPGA'ler veya gömülü sistemlerin UART (TTL) haberleşme hatları arasında yüksek kararlılıklı, tak-çalıştır (Plug & Play) veri aktarımı sağlayan **Silicon Labs CP2102-GMR** tabanlı özel bir **USB to UART Bridge** donanım tasarımını içermektedir. Tasarım süreci; entegre veri sayfası (datasheet) analizi, güç/ESD koruma devresi boyutlandırması, Altium Designer şematik çizimi ve 2D/3D PCB yerleşim adımlarını kapsamaktadır.


## 📌 Sistem Mimarisi ve Teknik Özellikler

**CP2102-GMR**, harici kristal osilatöre veya USB hat sonlandırma dirençlerine ihtiyaç duymadan tek yonga üzerinde USB 2.0 Full-Speed protokolünü asenkron seri arayüze dönüştüren yüksek entegrasyonlu bir denetleyicidir:

- **Ana Kontrolcü Entegre:** Silicon Labs **CP2102-GMR** (28-Pin QFN, 5 × 5 mm, Exposed Thermal Pad)
- **USB Uyumluluğu:** USB 2.0 Full-Speed (**12 Mbps**), dahili USB alıcı-verici (transceiver) ve **48 MHz** kalibre edilmiş dahili osilatör
- **Dahili Veri Tamponları (FIFO):** **640 Byte** Transmit (TX) Buffer ve **576 Byte** Receive (RX) Buffer ile yüksek hızlarda veri kaybı önleme
- **Desteklenen Baud Hızları:** **300 bps – 921.6 kbps / 1 Mbps** aralığı (5, 6, 7, 8 veri biti; Odd, Even, Mark, Space, None parite desteği)
- **Dahili Voltaj Regülatörü (REG0):** 4.0 V – 5.25 V USB girişinden **3.3 V** (maksimum **100 mA**) harici besleme çıkışı
- **Dahili EEPROM:** **1024 Byte** programlanabilir bellek (VID, PID, Seri Numarası ve Ürün Açıklaması özelleştirme imkanı)
- **Çalışma Sıcaklığı:** **-40°C ~ +85°C** endüstriyel sıcaklık aralığı (Θ<sub>JA</sub> = 32°C/W)
- **Sürücü Desteği:** Windows, macOS ve Linux için telifsiz Virtual COM Port (VCP) ve USBXpress sürücü uyumluluğu


## 📊 CP2102-GMR Elektriksel ve Donanım Parametreleri

| Parametre | Sembol | Min | Tipik | Maks | Birim | Tasarım Notu |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Regülatör Giriş Gerilimi** | V<sub>REGIN</sub> | 4.0 | 5.0 | 5.25 | V | USB VBUS hattından beslenir |
| **Çıkış / Çekirdek Gerilimi** | V<sub>DD</sub> | 3.0 | 3.3 | 3.6 | V | Harici devrelere maks. **100 mA** sağlar |
| **Normal Çalışma Akımı** | I<sub>REGIN</sub> | — | 20 | 26 | mA | V<sub>REG</sub> aktif durumda |
| **USB Askı (Suspend) Akımı** | I<sub>REGIN</sub> | — | 80 | 100 | µA | Düşük güç bekleme modu |
| **UART Çıkış Yüksek Gerilimi** | V<sub>OH</sub> | V<sub>DD</sub> - 0.7 | — | — | V | I<sub>OH</sub> = -3 mA yük altında |
| **UART Çıkış Düşük Gerilimi** | V<sub>OL</sub> | — | — | 0.6 | V | I<sub>OL</sub> = 8.5 mA yük altında |
| **VBUS Algılama Eşiği** | V<sub>VBUSTH</sub> | 1.0 | 1.8 | 2.9 | V | USB bağlantı tespiti |


## 🛠️ Donanım Tasarım Detayları ve Koruma Devreleri

Datasheet uygulama notları (Section 6 & Section 10) doğrultusunda kart kararlılığını artırmak için aşağıdaki çevre bileşenleri tasarıma dahil edilmiştir:

1. **Güç Filtreleme ve Dekuplaj (Decoupling):**
   - **REGIN (Pin 7) Girişi:** USB hattından gelen yüksek frekanslı gürültüleri bastırmak için entegre bacağına en yakın noktada **1.0 µF + 0.1 µF (100 nF)** paralel seramik kapasitör grubu kullanılmıştır.
   - **VDD (Pin 6) Çıkışı:** Dahili 3.3 V regülatör kararlılığını korumak ve harici yük geçişlerini karşılamak için **4.7 µF + 0.1 µF (100 nF)** kapasitörler yerleştirilmiştir.
2. **USB ESD ve Aşırı Gerilim Koruması:**
   - USB konnektörünün **VBUS**, **D+** ve **D-** hatları üzerine elektrostatik boşalma (ESD) darbe gerilimlerini sönümlemek amacıyla düşük kapasitanslı **TVS koruma diyotları** (SP0503BAHT veya eşdeğeri) eklenmiştir.
3. **Reset (RST) ve Askı (SUSPEND) Pin Kararlılığı:**
   - **RST (Pin 9):** Elektriksel gürültü bağışıklığını artırmak için **VDD** hattına **4.7 kΩ** pull-up direnci ile bağlanmıştır.
   - **SUSPEND (Pin 12):** Enerji verme ve reset anlarında pinin geçici olarak yüksek (floating high) kalmasını önlemek için GND'ye **10 kΩ** pull-down direnci eklenmiştir.
4. **Diferansiyel Empedans ve QFN-28 Termal Pad:**
   - **D+ (Pin 4)** ve **D- (Pin 5)** diferansiyel veri hatları paralel, eşit uzunlukta ve minimum via geçişiyle yönlendirilmiştir.
   - **QFN-28** kılıfın altındaki merkezi termal ped, hem toprak referansı (GND) hem de ısı dağılımı için via dizisiyle alt GND düzlemine bağlanmıştır.


## 🖼️ Şematik ve PCB Tasarım Görselleri

### 📄 Şematik Devre Tasarımı (`Main.SchDoc`)
*USB giriş koruma devresi, CP2102-GMR bağlantı topolojisi, güç filtreleme kapasitörleri ve UART/Modem kontrol pin çıkışları.*

![Şematik Tasarım](assets/schematic_cp2102.png)


### 🟩 2D PCB Yerleşim ve Yönlendirme (`PCB.PcbDoc`)
*Kompakt kart yerleşimi, D+/D- diferansiyel hat yönlendirmesi, dekuplaj kapasitörlerinin yerleşim yakınlığı ve GND düzlemi.*

![2D PCB Yerleşimi](assets/pcb_2d_layout.png)


### 🧊 3D PCB Görünümü (Üst ve Alt Katman)
*Bileşen yerleşimi, konnektör ergonomisi ve pin etiketlemelerinin (silkscreen) 3 boyutlu doğrulaması.*

![3D PCB Üst Görünüm](assets/pcb_3d_top.png)


## 📚 İncelenen Veri Sayfası (Datasheet) ve Proje Dosyaları

| Dosya / Kaynak | Açıklama | Bağlantı |
| :--- | :--- | :---: |
| **CP2102-GMR Datasheet (İncelenmiş)** | Silicon Labs CP2102/9 veri sayfası ve USB-UART mimari notları | [cp2102-gmr-datasheet.pdf](datasheets/cp2102-gmr-datasheet.pdf) |
| **Altium Şematik Dosyası** | Ana devre şeması | [Main.SchDoc](Main.SchDoc) |
| **Altium PCB Dosyası** | Baskı devre kartı yerleşimi | [PCB.PcbDoc](PCB.PcbDoc) |
| **Üretim Çıktıları (Outputs)** | Gerber, NC Drill ve BOM dosyaları | [outputs/](outputs/) |


## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır. Eğitim, araştırma ve donanım geliştirme projelerinde serbestçe kullanılabilir.
