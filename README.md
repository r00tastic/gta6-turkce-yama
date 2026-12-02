<div align="center">

<img src="assets/banner.svg" alt="GTA VI Türkçe Çeviri Yaması" width="100%"/>

# 🌴 GTA VI — Türkçe Çeviri Yaması <span style="color:#ff4d9b">(PS5)</span>

**Vice City sokaklarını, menülerini ve diyaloglarını kendi dilinde yaşa.**  
Oyun dosyalarını bozmadan, RPF arşivlerine dokunmadan çalışan **Runtime-Hook (Payload)** tabanlı Türkçe çeviri projesi.

[![Sürüm](https://img.shields.io/badge/Sürüm-v3.2-ff2e7e?style=for-the-badge&logo=github)](https://github.com/r00tastic/gta6-turkce-yama/releases/tag/v3.2)
[![Durum](https://img.shields.io/badge/Durum-Oynanabilir-brightgreen?style=for-the-badge)](.)
[![Kapsam](https://img.shields.io/badge/Kapsam-575.121%20Satır-7a5cff?style=for-the-badge)](.)
[![Platform](https://img.shields.io/badge/PS5-PPSA38500%20·%20v01.002.001-ff8a3d?style=for-the-badge)](.)
[![Diploma](https://img.shields.io/badge/Diyalog-~%2395-9cf?style=for-the-badge)](.)

**📦 [İndir (v3.2)](https://github.com/r00tastic/gta6-turkce-yama/releases/tag/v3.2)** · **🌐 [Canlı Durum](https://r00tastic.github.io/gta6-tr/)**

</div>

---

## 📸 Ekran Görüntüleri

<table align="center">
  <tr>
    <td align="center" width="33%">
      <a href="assets/screenshots/fotograf-studyo.png"><img src="assets/screenshots/fotograf-studyo.png" alt="Menü" width="100%"></a><br>
      <sub><b>Menü</b></sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/ayarlar-kredi.png"><img src="assets/screenshots/ayarlar-kredi.png" alt="Ayarlar" width="100%"></a><br>
      <sub><b>Ayarlar</b></sub>
    </td>
    <td align="center" width="33%">
      <a href="assets/screenshots/diyalog-ornek.png"><img src="assets/screenshots/diyalog-ornek.png" alt="Oyun içi diyalog" width="100%"></a><br>
      <sub><b>Oyun içi diyalog</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="assets/screenshots/ps5-gta6-tr.jpg"><img src="assets/screenshots/ps5-gta6-tr.jpg" alt="PS5 oyun içi Türkçe yama ekran görüntüsü" width="100%"></a>
</p>
<p align="center"><sub><b>Oyun içi görev ekranı</b> · PS5 · Türkçe yama</sub></p>

<p align="center"><sub>PS5 · <code>PPSA38500</code> · <code>v01.002.001</code></sub></p>

---

## ✨ Nedir, Nasıl Çalışır?

Klasik yamalar gibi onlarca gigabaytlık oyun arşivini (`RPF` / `PKG`) açıp yeniden paketlemez. Oyun çalışırken devreye giren hafif bir **payload (`.elf`)** kullanır:

- 🛡️ **Dosyalara dokunmaz** — Disktekiler olduğu gibi kalır; yamayı kapatıp orijinal hâliyle oynayabilirsin.
- ⚡ **Anında devreye girer** — Oyun bir metni basmak isteyince hook devreye girer, Türkçe karşılığını bellekte sunar.
- 🎮 **Kodlar %100 korunur** — `~INPUT_...~`, `~sl:...~`, `~o~` ikonları ve altyazı senkronları birebir yerinde.
- 🚫 **Kısaltma yok** — Cümleler kırpılmadı; sokak ağzı, mizah ve karakter tonu korundu.

---

## 📊 Güncel Durum

| Kategori | Durum | Açıklama |
| :--- | :---: | :--- |
| 🖥️ Menü / Arayüz / HUD | ✅ **%100** | Ayarlar, eğitimler, telefon arayüzü, bildirimler — doğal **"sen"** diliyle. |
| 🎯 Görev Hedefleri / Özetler | ✅ **%100** | Yönlendirmeler, karakter geçiş ipuçları, menü özetleri eksiksiz. |
| 💬 Hikâye / Altyazı / Diyalog | 🟡 **~%95** | Tüm satırlar çevrildi; **~55.000** satır sahne bağlamına göre elden geçirildi. Kalan yalnızca ince deyim/ton rötuşu. |
| 🔧 Teknik / Yapısal Sağlık | ✅ **0 Hata** | `0` bozuk etiket, `0` mojibake, `0` boş satır, `0` kırpık cümle. |

> 🏷️ **Marka kuralı:** *Vapid, Benefactor, Coil, Obey, Bravado, Real Dimez, Vice City, Leonida, Port Gellhorn* gibi isimler Türkçeye çevrilerek bozulmaz; orijinal hâliyle kalır.

---

## 🛠️ Kurulum

Bu yama, **kendi sahip olduğun** PS5 oyun kopyası (`PPSA38500` · `v01.002.001`) içindir.

### 1️⃣ İndir & Doğrula

[**Releases**](https://github.com/r00tastic/gta6-turkce-yama/releases/tag/v3.2) sayfasından `GTA6_TR_CEVIRI_V3.2.elf` dosyasını indir.

| | Değer |
|---|---|
| 📄 Dosya | `GTA6_TR_CEVIRI_V3.2.elf` |
| 📏 Boyut | `57.673.048` bayt (~55 MB) |
| 🔑 SHA-256 | `ef86f655589c590e4ed0704a2eda209251a145bc74a2670a38b475ab6594aec6` |

<details>
<summary>💡 <b>Windows'ta SHA-256 nasıl doğrulanır?</b></summary>

```powershell
Get-FileHash .\GTA6_TR_CEVIRI_V3.2.elf -Algorithm SHA256
```
Çıkan `Hash`, yukarıdakiyle birebir aynıysa dosya sağlamdır.
</details>

### 2️⃣ Payload'u Çalıştır → Oyuna Gir

> ⚠️ **Sıralama:** Payload oyunu bekler. İster önce payload'ı çalıştır, ister oyunu açıp sonra payload'ı çalıştır.

1. **Payload Manager**'ı aç, oyun **kapalıyken** `GTA6_TR_CEVIRI_V3.2.elf` dosyasını gönder ve çalıştır.
2. Çalışır çalışmaz sol üstte şu bildirim görünür:

   > **GTA VI Türkçe Yama yüklendi**  
   > Keyifli oyunlar! · by r00tastic

3. Şimdi **GTA VI**'yı başlat — payload oyunu yakalar, Türkçe sözlüğü belleğe bağlar.
4. Payload oyunu bulunca sözlüğü çözer ve yamayı kurar; bu birkaç saniye sürebilir. Doğrulama: oyunda **Options (☰)** menüsünü açtığında, **Ayarlar** sekmesi `Ayarlar · @r00tastic` olarak görünür.

> ℹ️ Bu sürüm, oyunun runtime belleğine bağlıdır; `PPSA38500` · `v01.002.001` dışındaki build'lerde çalışmaz.

---

## 💬 Geri Bildirim

Kulağa doğal gelmeyen bir deyim, yanlış hitap veya gözden kaçan satır görürsen:

1. **[Issues](../../issues)** sekmesinden kayıt aç.
2. Sahneyi (kim kiminle konuşuyor) ve ekrandaki Türkçe cümleyi yaz; ekran görüntüsü bonus!

---

## ⚖️ Yasal Uyarı

Gönüllü bir **hayran çalışmasıdır**; Rockstar Games, Take-Two veya Sony ile resmî bağlantısı yoktur. Detaylı bildirim: [docs/LEGAL.md](docs/LEGAL.md).

<div align="center">
  <sub>Hazırlayan: <b>@r00tastic</b> · Vice City'den sevgilerle 🌅</sub>
</div>
