<div align="center">
  <img src="assets/solem-banner.jpg" alt="Solem LuxDPI v1.6.0" width="100%" />

  <br/><br/>

  <h1>Solem LuxDPI · By LuxRest</h1>
  <p><strong>Windows 10 &amp; 11 için sürücüsüz, yerel TLS/SNI parçalama ve bağlantı yönetim merkezi</strong></p>

  <p>
    <a href="https://github.com/LuxRest/LuxDPI-Releases/releases/latest">
      <img src="https://img.shields.io/badge/Sürüm-v1.6.0-EC4899?style=for-the-badge" alt="Sürüm v1.6.0" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 | 11" />
    <img src="https://img.shields.io/badge/Çekirdek%20Sürücüsü-Gerekmez-10B981?style=for-the-badge" alt="Sürücü Yok" />
    <img src="https://img.shields.io/badge/Hizmet-LuxDPI%20Service-9333EA?style=for-the-badge" alt="LuxDPI Service" />
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/Lisans-MIT-10B981?style=for-the-badge" alt="MIT Lisansı" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Discord-%E2%9C%93-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" />
    <img src="https://img.shields.io/badge/Roblox-%E2%9C%93-E2231A?style=flat-square&logo=roblox&logoColor=white" alt="Roblox" />
    <img src="https://img.shields.io/badge/Wattpad-%E2%9C%93-FF500A?style=flat-square&logo=wattpad&logoColor=white" alt="Wattpad" />
    <img src="https://img.shields.io/badge/Pastebin%20%26%20Imgur-%E2%9C%93-1BB76E?style=flat-square" alt="Pastebin & Imgur" />
    <img src="https://img.shields.io/badge/Kick-%E2%9C%93-53FC18?style=flat-square&logo=kick&logoColor=black" alt="Kick" />
    <img src="https://img.shields.io/badge/Reddit-%E2%9C%93-FF4500?style=flat-square&logo=reddit&logoColor=white" alt="Reddit" />
    <img src="https://img.shields.io/badge/Ek%C5%9Fi%20S%C3%B6zl%C3%BCk-%E2%9C%93-81C14B?style=flat-square" alt="Ekşi Sözlük" />
    <img src="https://img.shields.io/badge/Wikipedia-%E2%9C%93-334155?style=flat-square&logo=wikipedia&logoColor=white" alt="Wikipedia" />
    <img src="https://img.shields.io/badge/Gofile%20%26%20Bitly-%E2%9C%93-EC4899?style=flat-square" alt="Gofile & Bitly" />
    <img src="https://img.shields.io/badge/%C3%96zel%20Siteler-%E2%9C%93-9333EA?style=flat-square" alt="Özel Siteler" />
  </p>

  <p>
    <a href="https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe">
      <img src="https://img.shields.io/badge/⬇%20İNDİR-LuxDPI--Setup.exe%20(v1.6.0)-EC4899?style=for-the-badge" alt="İndir" height="44" />
    </a>
    &nbsp;
    <a href="https://mertcangozutok.com/luxdpi">
      <img src="https://img.shields.io/badge/🌐%20WEB%20PORTAL-mertcangozutok.com%2Fluxdpi-111827?style=for-the-badge" alt="Web Portal" height="44" />
    </a>
  </p>

  <p>
    <a href="#-hızlı-kurulum">Kurulum</a> •
    <a href="#-kontrol-merkezi">Kontrol Merkezi</a> •
    <a href="#-servis-matrisi">Servis Matrisi</a> •
    <a href="#-mimari-ve-motor">Mimari</a> •
    <a href="#-performans-ve-doğrulama">Performans</a> •
    <a href="#-sss-ve-çözümler">SSS</a>
  </p>
</div>

---

## ⚡ Hızlı Kurulum

### 1. Tek Satır PowerShell Kurulumu *(SmartScreen Uyarısı Olmadan)*
Windows **PowerShell** penceresini açıp aşağıdaki komutu yapıştırarak `LuxDPI-Setup.exe` kurulumunu doğrudan başlatabilirsiniz:

```powershell
iwr "https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe" -OutFile "$env:TEMP\LuxDPI-Setup.exe"; Start-Process "$env:TEMP\LuxDPI-Setup.exe"
```

### 2. Kurulum Sihirbazı (`LuxDPI-Setup.exe`)
1. **[LuxDPI-Setup.exe](https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe)** dosyasını indirin ve çalıştırın *(tarayıcı SmartScreen uyarısı verirse **Ek bilgi → Yine de çalıştır** seçin)*.
2. Açılışta istediğiniz servisleri seçin *(varsayılan olarak **Discord** ve **Discord Rich Presence** aktiftir)*.
3. **`Kurulumu Başlat`** butonuna basın; sihirbaz `LuxDPI.exe` dosyasını kurar, `LuxDPI` Windows Hizmetini kaydeder ve korumayı otomatik başlatır.
4. Kurulu sistemde yükleyiciyi yeniden çalıştırdığınızda **Güncelle / Yeniden Yükle**, **Değiştir / Onar** ve **Kaldır** seçenekleriyle **Bakım Modu** açılır.

> [!CAUTION]
> **Çakışan DPI Araçları:** GoodbyeDPI, zapret, SpoofDPI veya ByeDPI gibi araçlar `WinDivert` sürücüsü kullandığından aynı anda çalıştırılmamalıdır. `LuxDPI-Setup.exe` kurulum sırasında çakışan hizmetleri otomatik tespit edip tek tıkla durdurma seçeneği sunar.

---

## 🖥️ Kontrol Merkezi

<p align="center">
  <img src="assets/gui.png" alt="Solem LuxDPI v1.6.0 Komuta Merkezi" width="100%" />
</p>

| Sekme | Modüller ve Yetenekler |
|---|---|
| **Ana Ekran** | Hero Güç Çekirdeği, **4 Canlı KPI** (`Aktif Servis`, `Anlık Ping`, `Anlık Hız`, `Toplam Veri`), 3 sütunlu Bento ızgarası, Hızlı Operatör Profilleri (`Türk Telekom`, `Superonline`, `TurkNet`, `Vodafone`) ve canlı bağlantı akışı. |
| **Hizmetler** | 9 hazır servis anahtarı, hazır paket kısayolları (`Oyuncu Paketi`, `Tümü`), **Özel Alan Adları** düzenleyicisi ve `.txt` içe/dışa aktarım. |
| **Ayarlar** | **Ağ & DNS** (Cloudflare `1.0.0.1 / 1.1.1.2 / 1.1.1.3`, Şifreli DoH, 6 manuel strateji), **Hız & Teşhis** (canlı yöntem ms ölçümü, sistem teşhisi), **Tercihler & RPC** (3 canlı tema: *Solem Magenta / Siber Mavi / Zümrüt Yeşil*, TR/EN, Oyun Modu, Uygulama İzleyici, otomatik **Discord Rich Presence** ve `.lux` profil yedekleme). |
| **Kayıtlar** | Gerçek zamanlı bağlantı günlüğü, alan adı/hata filtreleme, panoya kopyalama ve destek logu dışa aktarma. |

---

## 🧩 Servis Matrisi

| Servis | Kapsam | Açıklama |
|---|---|---|
| **Discord** | 26 alan adı | Masaüstü istemcisi, web (`discord.com`), medya ve CDN uç noktaları |
| **Roblox** | 62 alan adı | Giriş, web, API, varlık dağıtımı ve `gamejoin` uç noktaları |
| **Kick** | 5 alan adı | Canlı yayın akışları ve sohbet bağlantıları |
| **Wattpad** | 7 alan adı | Hikaye akışı ve medya sunucuları |
| **Pastebin & Imgur** | 6 alan adı | Kod/metin paylaşımı ve görsel barındırma |
| **Reddit** | 8 alan adı | Topluluk akışı, medya ve API uç noktaları |
| **Ekşi Sözlük** | 4 alan adı | Web ve görsel sunucuları |
| **Wikipedia** | 4 alan adı | Ansiklopedi ve medya kaynakları |
| **Gofile & Bitly** | 9 alan adı | Dosya indirme ve kısa bağlantı çözümleme |
| **Özel Siteler** | Sınırsız | Kullanıcının eklediği özel alan adları ve hazır paketler |

---

## ⚙️ Mimari ve Motor

<p align="center">
  <img src="assets/flow.svg" alt="Solem LuxDPI v1.6.0 Trafik Mimarisi" width="100%" />
</p>

**Solem LuxDPI**, tüm sistem trafiğini tünellemek veya çekirdek sürücüsü yüklemek yerine yalnızca seçilen servislerin ilk TLS `ClientHello` paketini yerel `127.0.0.1:443` proxy'sinde böler. Gerçek IP adresleri **Cloudflare (1.1.1.1)**, **Google (8.8.8.8)** ve **AdGuard** şifreli DoH sunucularından çözülür.

| Strateji | Çalışma Prensibi | Öncelik |
|---|---|---|
| `oob` | Alan adının 1. baytından sonra 1 bayt TCP OOB acil verisi ekler | Birincil / En hızlı |
| `oob2` | OOB baytını paket başlangıcında uygular | Yüksek hız |
| `tlsrec` | ClientHello paketini iki ayrı TLS kaydına böler | Hızlı |
| `recfrag` | TLS kaydı bölme + 1 baytlık TCP parçalaması uygular | Dengeli |
| `multi` | SNI alan adını 3'er baytlık çoklu TLS kayıtlarına ayırır | Uyum odaklı |
| `frag` | Paket başını 1 baytlık TCP dilimleriyle iletir | Son çare |

📖 **Teknik ayrıntılar:** [NASIL-CALISIR.md](NASIL-CALISIR.md) · **Sürüm geçmişi:** [CHANGELOG.md](CHANGELOG.md)

---

## ⚡ Performans ve Doğrulama

| Ölçüm Senaryosu | CPU | Bellek |
|---|---|---|
| Boşta bekleme | **%0** | ~7 MB |
| 1 saat aktif Discord kullanımı | toplam **2,7 sn** (%0,0025) | ~7 MB |
| 102 MB tam hız dosya indirme | **%0,28** | ~85 MB |
| 100 eşzamanlı bağlantı | **0,5 sn** | ~85 MB |

**SHA256 Bütünlük Kontrolü:**
```powershell
Get-FileHash .\LuxDPI-Setup.exe -Algorithm SHA256
```

---

## 🛠️ SSS ve Çözümler

<details>
<summary><b>Sistem Gereksinimleri Nelerdir?</b></summary>

- **İşletim Sistemi:** Windows 10 (1809+) veya Windows 11. Ek runtime gerekmez.
- **Yetki:** Kurulum, `hosts` güncellemesi ve `LuxDPI` Windows Hizmeti kaydı için yönetici izni.
- **Port:** Yerel `443` portu başka bir uygulama (IIS, XAMPP, VMware vb.) tarafından kullanılmamalıdır.
</details>

<details>
<summary><b>Tarayıcıda "Güvenli DNS (DoH)" açıkken siteler açılmıyorsa</b></summary>

Chrome, Edge veya Firefox içinde **Güvenli DNS** ayarı etkinse tarayıcı Windows `hosts` dosyasını atlayabilir. Tarayıcı ayarlarından Güvenli DNS'i kapatıp sayfayı yenileyin.
</details>

<details>
<summary><b>Oyunlarda ping artar mı veya ban riski var mı?</b></summary>

Hayır. LuxDPI VPN değildir; oyun dosyalarına veya belleğine dokunmaz ve oyun içi UDP trafiğini yerel proxy'den geçirmez.
</details>

<details>
<summary><b>Nasıl tamamen kaldırılır?</b></summary>

Uygulama içindeki **Kaldır** butonunu veya `LuxDPI-Setup.exe` içindeki **Kaldır** seçeneğini kullanın; tüm `hosts` kayıtları, `LuxDPI` Windows Hizmeti ve uygulama dosyaları eksiksiz temizlenir.
</details>

---

## 🤝 Katkı

Hata bildirmek, öneride bulunmak veya geliştirmeye katkıda bulunmak için [Issue](https://github.com/LuxRest/LuxDPI-Releases/issues) veya Pull Request açabilirsin. Projeyi faydalı bulduysan ⭐ vermeyi unutma.

## ⚖️ Sorumluluk reddi

Bu proje eğitim amaçlıdır ve kişisel kullanım içindir. Kullanımından doğabilecek her türlü sorumluluk kullanıcıya aittir. Proje Discord Inc. veya Roblox Corporation ile hiçbir şekilde bağlantılı değildir.

---

<p align="center">
  © 2026 <strong>LuxRest</strong> · <a href="https://mertcangozutok.com">mertcangozutok.com</a> · <a href="https://msourstory.com">msourstory.com</a>
</p>
