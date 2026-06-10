## 🚀 Son Yenilikler (v2.0.0)

Mevcut sürümde yapılan en önemli güncellemeler:
* 🌍 **7 Yeni Bölge Sistemi:** Haritaya göre otomatik değişen 7 farklı coğrafi hat entegre edildi.
* 🔒 **Gelişmiş Lisans:** Bilgisayar kilidi (HWID) ve zaman hilesi korumaları eklendi.
* ⏱️ **Arayüz Geliştirmeleri:** Yazı büyütme/küçültme butonları ve donmayan asenkron bulut bağlantısı sağlandı.
* 📡 **Yerel Ağ Kontrolü:** Komutlar artık internete gerek kalmadan doğrudan yerel ağdan ampule iletiliyor.

👉 Tüm geçmiş sürümlerin ve detaylı değişikliklerin tam listesi için **[CHANGELOG.md](CHANGELOG.md)** dosyamıza göz atabilirsiniz.

# Simulator-World-Light
ETS 2 Telemetry Smart Light Sync
╔═══════════════════════════════════════════════╗
║               Created by zar0ks                 ║
╚═══════════════════════════════════════════════╝
ETS2 Lighting Hub - Kurulum Kılavuzu
1. Hazırlık ve Donanım Gereksinimleri

Akıllı Lamba: "Smart Life" veya "Şımart" uygulaması ile uyumlu, Wi-Fi özellikli bir akıllı ampul/lamba. (Not: Şımart SM-SLI AC200V 9W E27 modeli ile test edilmiştir, diğer modellerde çalışma garantisi verilmemektedir.)

Ağ: Lambanızı kurarken telefonunuzun ve lambanın 2.4GHz frekanslı bir Wi-Fi ağına bağlı olması gerekmektedir (5GHz ağları desteklenmez).

Mobil Uygulama Bağlantısı: Öncelikle telefonunuza "Smart Life" veya "Tuya Smart" uygulamasını indirin. Akıllı lambanızı bu uygulama üzerinden ekleyin ve lambanın uygulama içinden kontrol edilebilir (açılıp/kapanabilir) olduğundan emin olun. Bu adım yapılmadan diğer adımlar çalışmayacaktır.

2. Tuya IoT Platform Bağlantısı

https://iot.tuya.com/ adresinden bir hesap oluşturun.

Cloud -> Development -> Create Cloud Project yolunu izleyin:

Industry: Smart Home

Development Method: Custom

Data Center: Central Europe Data Center (Önemli!)

Devices -> Link App Account sekmesine tıklayın ve Add App Account butonunu kullanın.

Karşınıza çıkan QR kodunu, telefonunuzdaki Smart Life uygulamasına girip "Profil" sekmesindeki QR kod okuyucu ile okutarak hesabınızı onaylayın.

Tuya panelinde Devices -> All Devices kısmında lambanızı görüyorsanız bağlantı başarıyla tamamlanmıştır.

3. Gerekli Bilgilerin Alınması

Projenizin Overview sekmesinden Access ID/Client ID ve Access Secret/Client Secret bilgilerini kopyalayın.

Devices -> All Devices kısmından lambanızın ID bilgisini alın.

4. Yazılım Gereksinimleri

ETS2 Telemetry Server: Hız, devir, oyun saati gibi verileri almak için bu bağlantıdan " https://github.com/funbit/ets2-telemetry-server "Telemetry Server'ı indirin ve kurun.

Telemetry programını açın ve karşınıza gelen Telemetry API URL bilgisini (genellikle http://127.0.0.1:25555/api/ets2/telemetry) not edin.

5. Yapılandırma ve Başlatma

"ETS2 Lighting Hub" programını çalıştırın.

"⚙️ AYARLAR" butonuna tıklayın.

Tuya'dan aldığınız bilgileri ve not ettiğiniz Telemetry URL'yi girin.

"KAYDET & YENİLE" butonuna basın. Program kendini yeniden başlatacaktır.

Ayarlar menüsündeki TEST AÇ / KAPAT butonları ile ampul ile bağlantınızı kontrol edin. Eğer bu çalışıyorsa ets2 de çalışacaktır
*************************************************
* *
* [  Created by: zar0ks  ]             *
* *
*************************************************
# Simulator-World-Light
ETS 2 Telemetry Smart Light Sync

╔═══════════════════════════════════════════════╗
║                Created by zar0ks              ║
╚═══════════════════════════════════════════════╝

## ETS2 Lighting Hub - Installation Guide

### 1. Preparation and Hardware Requirements

*   **Smart Bulb:** A Wi-Fi-enabled smart bulb/lamp compatible with the **"Smart Life"** or **"Şımart"** app. *(Note: This software has been fully tested and verified with the Şımart SM-SLI AC200V 9W E27 model; compatibility with other models is not guaranteed).*
*   **Network:** During the initial setup, both your smartphone and the smart bulb must be connected to a **2.4GHz Wi-Fi** network (5GHz networks are not supported).
*   **Mobile App Connection:** First, download the "Smart Life" or "Tuya Smart" app on your phone. Pair your smart bulb within the app and ensure it can be controlled (turned on/off) successfully. **This step is mandatory; otherwise, the software will not work.**

---

### 2. Tuya IoT Platform Connection

1. Go to [https://iot.tuya.com/](https://iot.tuya.com/) and create an account.
2. Navigate to **Cloud** -> **Development** -> **Create Cloud Project**:
    *   **Industry:** Smart Home
    *   **Development Method:** Custom
    *   **Data Center:** Central Europe Data Center *(Crucial Step!)*
3. Go to the **Devices** -> **Link App Account** tab and click the **Add App Account** button.
4. Open the *Smart Life* app on your phone, go to the **Profile** tab, open the QR code scanner, and scan the QR code displayed on your monitor to authorize your account.
5. If you can see your smart bulb under **Devices** -> **All Devices** on the Tuya panel, the connection is successful.

---

### 3. Gathering Required Credentials

*   Go to the **Overview** tab of your Tuya project and copy the **Access ID / Client ID** and **Access Secret / Client Secret**.
*   Go to **Devices** -> **All Devices** and copy your bulb's **Device ID**.

---

### 4. Software Requirements

*   **ETS2 Telemetry Server:** To fetch live game data (speed, RPM, in-game time, etc.), download and install the Telemetry Server from this link: [https://github.com/funbit/ets2-telemetry-server](https://github.com/funbit/ets2-telemetry-server)
*   Launch the Telemetry program and note down the Telemetry API URL (usually `http://127.0.0.1:25555/api/ets2/telemetry`).

---

### 5. Configuration and Launch

1. Launch the **"ETS2 Lighting Hub"** application.
2. Click the **"⚙️ AYARLAR" (SETTINGS)** button.
3. Enter the credentials you gathered from Tuya along with your Telemetry URL.
4. Click the **"KAYDET & YENİLE" (SAVE & REFRESH)** button. The application will automatically restart to apply changes.
5. Use the **TEST AÇ / KAPAT (TEST ON / OFF)** buttons in the settings menu to check the connection with your bulb. If the bulb responds to the test buttons, it will seamlessly work in ETS 2 as well!

*************************************************
*                                               *
*           [  Created by: zar0ks  ]            *
*                                               *
*************************************************
## 👥 Credits & Acknowledgments
This project relies on the amazing open-source telemetry infrastructure provided by **funbit**. Special thanks to the creator of the [ETS2 Telemetry Server](https://github.com/funbit/ets2-telemetry-server) for making this synchronization possible!
