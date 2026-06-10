# 📋 Changelog (Simulator World V2)

## 🚀 v2.0.0 (Yakında)

### ➕ Eklenecekler

#### 🌍 Bölge Sistemi
* 7 Tane bölge eklendi:
  * 📍 İSKANDİNAVYA HATTI
  * 📍 KUZEY HATTI
  * 📍 ORTA AVRUPA HATTI
  * 📍 BATI AVRUPA HATTI
  * 📍 DOĞU AVRUPA HATTI
  * 📍 AKDENİZ HATTI
  * 📍 BİRLEŞİK KRALLIK HATTI
* Bölgelere özel güneş doğuş-batış özellikleri eklendi.
* Her bölge kendine has ayrı doğuş-batış saatleriyle lambayı kontrol ediyor.

#### 🔒 Lisans & Güvenlik
* Licence Key sistemi eklendi.
* Çeşitli güvenlik metotları eklendi.

#### ⚙️ Ayarlar Sekmesi
* ⏱️ Lamba güncelleme sıklığı seçme ayarı eklendi.
* 📡 IP Adresi ve Local Key'i otomatik çekme özelliği eklendi.
* 📝 Cihaz Adı kutucuğu eklendi.
* 🔑 Local Key kutucuğu eklendi.
* 🌐 IP Adresi kutucuğu eklendi.

#### 🖥️ Ana Ekran
* 🔎 Durum kutusunun yazı büyüklüğünü kontrol eden **"KÜÇÜLT"** ve **"BÜYÜT"** butonları eklendi.
* 🌍 Bölge Ayarları butonu eklendi.
* ↩️ Varsayılanları Sıfırla butonu eklendi.

#### 🗺️ Bölge Ayarları Penceresi
* 🌅 Bölgelere kişisel doğuş-batış saatleri güncelleme özelliği eklendi.
* ❄️ Kuzey Hattı için **"Beyaz Geceler"** modu eklendi.

---

### 🔄 Değiştirilecekler
* 📡 Cloud üzerinden komut gönderme bitti. Artık komutlar yerel ağdan ampule gidiyor, internet bağlantısı şart değil!
* 🟢 **"BAŞLAT"** deyince otomatik olarak lambaya aç-kapat komutları gönderiliyor.

---

### ❌ Kaldırılanlar

#### ⚙️ Ayarlar Sekmesi
* Ayarlar kısmındaki "Test Aç" ve "Test Kapat" butonları kaldırıldı.
* "Kaydet ve Yenile" butonu kaldırıldı.
* Sistem Canlı Durumu Bilgi Ekranı kaldırıldı.

---

### 🛠️ Düzeltmeler
* 🌐 Tuya bağlantı hataları düzeltildi.
* 💡 Lamba kontrolünün ilerleyen saatlerde durması sorunu düzeltildi.

---

## 📌 v1.0.0

### ✨ Özellikler
* 🚛 ETS 2 oyun saati senkronizasyonu.
* 💡 Tuya akıllı ampul kontrolü.
* 📂 `config.json` dosya desteği.
