<p align="center">
  <img src="assets/solem-banner.jpg" alt="Solem LuxDPI v1.6.0" width="100%">
</p>

<h1 align="center">Solem LuxDPI</h1>

<p align="center">
  <strong>Windows için sürücüsüz, yerel ve yüksek performanslı SNI/DPI atlatma istemcisi</strong>
</p>

<p align="center">
  <a href="https://github.com/LuxRest/LuxDPI-Releases/releases/latest"><img src="https://img.shields.io/badge/v1.6.0-Solem%20LuxDPI-EC4899?style=for-the-badge" alt="v1.6.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCc%C3%BC-Yok-10B981?style=for-the-badge" alt="Sürücü Yok">
  <img src="https://img.shields.io/badge/Windows%20Hizmeti-LuxDPI-9333EA?style=for-the-badge" alt="Windows Hizmeti">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Discord-%E2%9C%93-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord">
  <img src="https://img.shields.io/badge/Roblox-%E2%9C%93-E2231A?style=flat-square&logo=roblox&logoColor=white" alt="Roblox">
  <img src="https://img.shields.io/badge/Wattpad-%E2%9C%93-FF500A?style=flat-square&logo=wattpad&logoColor=white" alt="Wattpad">
  <img src="https://img.shields.io/badge/Pastebin%20%26%20Imgur-%E2%9C%93-1BB76E?style=flat-square" alt="Pastebin & Imgur">
  <img src="https://img.shields.io/badge/Kick-%E2%9C%93-53FC18?style=flat-square&logo=kick&logoColor=black" alt="Kick">
  <img src="https://img.shields.io/badge/Reddit-%E2%9C%93-FF4500?style=flat-square&logo=reddit&logoColor=white" alt="Reddit">
  <img src="https://img.shields.io/badge/Ek%C5%9Fi%20S%C3%B6zl%C3%BCk-%E2%9C%93-81C14B?style=flat-square" alt="Ekşi Sözlük">
  <img src="https://img.shields.io/badge/Wikipedia-%E2%9C%93-334155?style=flat-square&logo=wikipedia&logoColor=white" alt="Wikipedia">
  <img src="https://img.shields.io/badge/Gofile%20%26%20Bitly-%E2%9C%93-EC4899?style=flat-square" alt="Gofile & Bitly">
  <img src="https://img.shields.io/badge/%C3%96zel%20Siteler-%E2%9C%93-9333EA?style=flat-square" alt="Özel Siteler">
</p>

<p align="center">
  <a href="https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe">
    <img src="https://img.shields.io/badge/%E2%AC%87%20%C4%B0ND%C4%B0R-LuxDPI--Setup.exe%20(v1.6.0)-EC4899?style=for-the-badge" alt="İndir" height="42">
  </a>
</p>

<p align="center">
  <a href="#-kurulum">Kurulum</a> •
  <a href="#-arayüz-ve-özellikler">Arayüz</a> •
  <a href="#-nasıl-çalışıyor">Nasıl Çalışır?</a> •
  <a href="#performans">Performans</a> •
  <a href="#guvenlik">Güvenlik</a> •
  <a href="#-sorun-giderme">Sorun Giderme</a> •
  <a href="#-sık-sorulan-sorular">SSS</a>
</p>

---

**Solem LuxDPI**, yalnızca seçtiğin servislerin bağlantılarını yerel TLS SNI parçalama motoruyla işleyen bağımsız bir Windows uygulaması ve sistem hizmetidir. Tüm sistem trafiğini tünellemez, çekirdek (kernel) sürücüsü kurmaz, oyun pingini artırmaz ve diğer sitelere dokunmaz.

## ✨ Öne Çıkanlar

| Modül | Açıklama |
|---|---|
| 🎮 **9 Hazır Servis + Özel Siteler** | Discord, Roblox, Wattpad, Pastebin & Imgur, Kick, Reddit, Ekşi Sözlük, Wikipedia, Gofile & Bitly ve kendi ekleyeceğin özel alan adları. |
| 🧩 **Tek Bağımsız Uygulama & Hizmet** | `LuxDPI-Setup.exe` ile kurulur, `LuxDPI` Windows Hizmeti (`services.msc`) olarak arka planda sessizce çalışır. Sürücü veya harici runtime gerektirmez. |
| 🔒 **VPN Değildir** | Trafik uzak bir sunucuya yönlendirilmez; doğrudan hedef sunucuya bağlanılır. Hız düşmez, ping artmaz. |
| 🎯 **Seçici Yönlendirme** | Yalnızca aktif ettiğin servislerin alan adları `127.0.0.1` yerel proxy üzerinden geçer; kalan tüm internet trafiği normal rotasından devam eder. |
| 🛡️ **Uygulamalara Müdahale Etmez** | DLL enjekte etmez, Discord veya Roblox dosyalarını değiştirmez. İstemci güncellemeleri sorun çıkarmaz. |
| 🌐 **Her Operatöre Uyum (Otomatik Mod)** | Türk Telekom, Superonline, Vodafone ve TurkNet profilleriyle uyumludur. 6 farklı atlatma yöntemini sırayla dener, hattında çalışan en hızlı yöntemi öğrenip kaydeder. |
| 📊 **Canlı Monitör & Rich Presence** | Anlık aktif oturum, trafik hızı (KB/sn), ping (ms), canlı yöntem hız testi, tema seçimi (Solem Magenta / Siber Mavi / Zümrüt Yeşil) ve Discord Rich Presence desteği. |

---

## 🚀 Kurulum

> [!CAUTION]
> **Çakışan DPI araçlarını kurulumdan önce kaldır!**
> GoodbyeDPI, zapret, DPIscord, SpoofDPI, ByeDPI, GreenTunnel ve PowerTunnel gibi araçlar LuxDPI ile **aynı anda çalışamaz**. Ayrıca Discord için aktif bir **VPN** veya **proxy** varsa kapat.
>
> - **GoodbyeDPI:** klasöründeki `service_remove.cmd` dosyasını yönetici olarak çalıştır, ardından klasörü sil.
> - **zapret:** `service.bat` → *Remove Services* seç, ardından klasörü sil.
> - **Otomatik Algılama:** Unutsan bile LuxDPI çakışan hizmetleri ve eski `hosts` satırlarını otomatik tespit eder; tek tıkla durdurup temizler.

### ⚡ Hızlı Kurulum (SmartScreen Uyarısı Olmadan)

Windows Başlat menüsünden **PowerShell** açıp aşağıdaki tek satırı yapıştırarak `LuxDPI-Setup.exe` kurulumunu SmartScreen uyarısı olmadan doğrudan başlatabilirsin:

```powershell
iwr "https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe" -OutFile "$env:TEMP\LuxDPI-Setup.exe"; Start-Process "$env:TEMP\LuxDPI-Setup.exe"
```

### Adım Adım Kurulum

1. Yukarıdaki PowerShell komutuyla başlat veya **[LuxDPI-Setup.exe](https://github.com/LuxRest/LuxDPI-Releases/releases/latest/download/LuxDPI-Setup.exe)** dosyasını indirip çalıştır *(tarayıcıdan indirildiğinde Windows SmartScreen çıkarsa **Ek bilgi → Yine de çalıştır** diyebilirsin)*.
2. Açılış ekranının ardından açmak istediğin servisleri seç (varsayılan olarak **Discord** ve **Discord Rich Presence** seçili gelir).
3. **`Kurulumu Başlat`** butonuna bas; yükleyici `LuxDPI.exe` dosyasını `Program Files\LuxDPI` altına kopyalar, `LuxDPI` Windows Hizmetini kaydeder ve korumayı otomatik başlatır.
4. Kurulum tamamlandığında masaüstü kısayolundan veya sistem tepsisinden **Solem LuxDPI** arayüzüne dilediğin zaman ulaşabilirsin (`Ctrl+Shift+L`).

<p align="center">
  <img src="assets/gui.png" alt="Solem LuxDPI v1.6.0 Arayüzü" width="560">
</p>

> [!IMPORTANT]
> **Kurulum Sonrası Bakım Modu:** Bilgisayarında LuxDPI zaten kuruluysa `LuxDPI-Setup.exe` dosyasını tekrar çalıştırdığında **Güncelle**, **Değiştir / Onar** ve **Kaldır** seçenekleriyle Maintenance Mode açılır.

> [!WARNING]
> **Antivirüs Uyarısı (Kaspersky vb.):** Kurulum ve servis değişiklikleri sırasında Windows `hosts` dosyası güncellenir. Antivirüsün bu dosyayı koruyorsa işlem sırasında kısa süreliğine duraklatıp sonrasında tekrar açabilirsin.

### Sistem Gereksinimleri

| Bileşen | Gereksinim |
|---|---|
| ✅ **İşletim Sistemi** | Windows 10 (1809 ve sonrası) / Windows 11 (Home, Pro, Education). Ek kurulum gerekmez. |
| ✅ **Yetki** | Yönetici izni (yalnızca kurulum, `hosts` güncellemesi, hizmet kaydı ve kaldırma sırasında). |
| ❌ **Desteklenmeyenler** | Windows 7 / 8 / 8.1 desteklenmez. |
| ⚠️ **Port Gereksinimi** | `443` portu boş olmalıdır (XAMPP/Apache, IIS, VMware gibi port kullanan yazılımlar varsa kapatılmalıdır). |

---

## 🖱️ Arayüz ve Özellikler

Solem LuxDPI, 4 ana sekmeden oluşan modern bir kontrol paneline sahiptir:

| Sekme / Araç | İşlev |
|---|---|
| **Genel Bakış** | Tek tıkla `Uygula` / `Durdur`, Hızlı Erişim anahtarları (`Discord`, `Roblox`, `Kick`, `Wattpad`), aktif yöntem, DNS durumu ve canlı trafik grafiği (oturum sayısı, KB/sn, ms). |
| **Servisler** | Tüm 9 hazır servisi (`Discord`, `Roblox`, `Wattpad`, `Pastebin & Imgur`, `Kick`, `Reddit`, `Ekşi Sözlük`, `Wikipedia`, `Gofile & Bitly`) açıp kapatma ve **Özel Siteler** yöneticisi. |
| **Ağ & DNS** | 6 atlatma yönteminden manuel seçim, operatör profilleri, Cloudflare DNS (`1.0.0.1 · 1.1.1.1`) / DHCP geçişi, **Canlı Yöntem Hız Testi**, tema renkleri, sistem teşhisi, profil yedekleme/yükleme, Oyun Modu, Uygulama İzleyici ve **Discord Rich Presence**. |
| **Kayıtlar** | Gerçek zamanlı bağlantı akışı, kullanılan yöntem etiketleri (`[oob]`, `[tlsrec]` vb.) ve hata/çakışma kayıtları. |
| **Alt Araçlar** | `Onar` (hosts ve hizmeti sıfırdan onarır), `Kaldır` (tüm izleri temizler), `Güncelleme Denetle` (yeni sürümleri kontrol eder). |

---

## 🔍 Nasıl Çalışıyor?

<p align="center">
  <img src="assets/flow.svg" alt="LuxDPI Çalışma Şeması" width="100%">
</p>

Türkiye'deki erişim engelleri ağırlıklı olarak **DPI / SNI** incelemesine dayanır. HTTPS bağlantısı kurulurken hedef alan adı (SNI) ilk pakette düz metin olarak gönderilir; operatör DPI cihazı engelli bir alan adı gördüğünde bağlantıyı keser. Discord gibi servislerde buna ek olarak DNS engeli de uygulanır; bu nedenle tek başına DNS değiştirmek yeterli değildir.

**LuxDPI süreci 5 adımda yönetir:**

1. **`hosts` Yönlendirmesi:** Seçilen servislerin alan adları yerel makineye (`127.0.0.1`) yönlendirilir.
2. **Şifreli DNS (DoH):** Yerel **LuxDPI** proxy bağlantıyı karşılar ve gerçek IP adresini Cloudflare (`1.1.1.1`), Google (`8.8.8.8`) ve AdGuard'ın şifreli DoH sunucuları üzerinden çözer.
3. **TLS ClientHello Parçalama:** İlk TLS paketi alan adının ortasından bölünerek gönderilir; DPI cihazı alan adını bütün olarak okuyamadığı için bağlantıyı kesemez.
4. **Otomatik Yöntem Öğrenimi:** Operatörlerin DPI cihazları farklı davranabildiği için bir yöntem yanıt almazsa proxy sonraki yönteme geçer, çalışan en hızlı stratejiyi kaydeder ve sonraki açılışlarda doğrudan onu kullanır.
5. **Kesinti & Ağ Değişikliği Koruması:** İnternet kopmasında yöntemi boşa değiştirmez; ağ değiştiğinde (Wi-Fi / Ethernet geçişi) en hızlı yöntemi yeniden doğrular.

### Desteklenen 6 Atlatma Yöntemi

| Yöntem | Teknik Davranış | Hız / Kullanım |
|---|---|---|
| `oob` | Alan adının 1. baytından sonra 1 baytlık TCP **OOB (acil veri)** gönderir; sunucu yok sayar, DPI akışı yanlış birleştirir. | En hızlı, birincil |
| `oob2` | OOB baytını paketin en başında uygular. | En hızlı |
| `tlsrec` | ClientHello paketini alan adının 1. harfinden **iki ayrı TLS kaydına** böler. | Hızlı |
| `recfrag` | `tlsrec` ile birlikte alan adı bölümünü **1 baytlık TCP paketleriyle** iletir. | Orta |
| `multi` | Alan adını **3'er baytlık çoklu TLS kayıtlarına** böler. | Orta |
| `frag` | Paket başlangıcını **1 baytlık TCP parçalarına** ayırarak gönderir. | Yavaş, son çare |

Şifreli trafik **çözülmez veya değiştirilmez**; proxy yalnızca ilk paketi böler, kalan veriyi olduğu gibi aktarır. Bu nedenle sisteme kök sertifika kurulmaz.

> [!NOTE]
> **Roblox oyun sunucuları** oyun içi bağlantıda UDP kullanır ve doğrudan IP üzerinden haberleşir. LuxDPI; Roblox'un giriş, web sitesi, API ve oyuna katılım (`gamejoin`) bağlantılarını açar.

📖 **Detaylı teknik inceleme:** [NASIL-CALISIR.md](NASIL-CALISIR.md)

<details>
<summary><b>Dosyalar ve Sisteme Yapılan Değişiklikler</b></summary>

| Bileşen | Görev |
|---|---|
| `LuxDPI.exe` | Arayüz, sistem tepsisi, `LuxDPI` Windows Hizmeti (`--service`) ve yerel DPI proxy motoru. |
| `LuxDPI-Setup.exe` | Kurulum, güncelleme, onarım ve kaldırma sihirbazı. |

**Sistem Değişiklikleri:**

- `C:\Windows\System32\drivers\etc\hosts` dosyasına `# >>> LuxDPI` bloğu eklenir; ilk değişiklikten önce `hosts.luxdpi.bak` yedeği alınır.
- Kurulum dizininde `luxdpi.log`, `luxdpi-strategy.txt`, `luxdpi-dns.txt` ve `luxdpi-stats.txt` tutulur.
- `LuxDPI` adlı Windows Hizmeti (`services.msc`) otomatik başlatma ile kaydedilir.
- `Kaldır` işlemi tüm `hosts` kayıtlarını, hizmeti ve ayarları eksiksiz geri alır.

**Yönlendirilen Ana Alan Adları:**

- **Discord:** `discord.com`, `discord.gg`, `discordapp.com`, `discordapp.net`, `discord.media`, `discordcdn.com` ve alt alan adları (26 adres).
- **Roblox:** `roblox.com`, `www.roblox.com`, `apis.roblox.com`, `auth.roblox.com`, `gamejoin.roblox.com`, `assetdelivery.roblox.com` ve API adresleri (62 adres; `rbxcdn.com` engelli olmadığı için hariç tutulur).
- **Diğer Servisler:** Wattpad, Pastebin & Imgur, Kick, Reddit, Ekşi Sözlük, Wikipedia, Gofile & Bitly alan adları (`src/Services.cs`).

</details>

---

<a id="performans"></a>
## ⚡ Performans: Bilgisayarı Yormaz

LuxDPI arka planda sürekli çalışır ancak sistem kaynaklarını neredeyse hiç tüketmez:

| Durum | CPU Kullanımı | Bellek |
|---|---|---|
| 💤 Boşta | **%0** | ~7 MB |
| 💬 1 saat normal Discord kullanımı | toplam **2,7 saniye** (ortalama %0,0025) | ~7 MB |
| 📥 102 MB dosya indirme, tam hız | işlemcinin **%0,28**'i | ~85 MB |
| 🔀 100 eşzamanlı bağlantı | 0,5 saniye, hepsi başarılı | ~85 MB |

- **Hız kaybı yok:** Aynı 102 MB'lık dosya doğrudan bağlantıda 8,0 MB/sn, LuxDPI üzerinden 9,7 MB/sn hızla indirilmiştir; sınır tamamen internet hattındır.
- **Ping artmaz:** Proxy yerel bilgisayarda çalışır; trafik VPN gibi başka ülkelere yönlendirilmez.
- **Oyunlara dokunmaz:** Roblox oyun içi UDP trafiği ve Discord sesli/görüntülü sohbet paketleri proxy üzerinden geçmez.

---

<a id="guvenlik"></a>
## 🛡️ Güvenlik ve Doğrulama

LuxDPI yalnızca seçilen servislerin ilk TLS paketini böler; sistemden veri toplamaz, uzaktan dosya indirip çalıştırmaz. Yaptığı tek dış DNS sorgusu Cloudflare (`1.1.1.1`), Google (`8.8.8.8`) ve AdGuard DoH sunucularına gerçek IP adresini öğrenmek içindir.

**Dosya bütünlüğünü doğrulamak için:**

```powershell
Get-FileHash .\LuxDPI-Setup.exe -Algorithm SHA256
```

Her sürümün SHA256 özetleri ve VirusTotal bağlantıları [Releases](https://github.com/LuxRest/LuxDPI-Releases/releases) sayfasında paylaşılır.

> [!NOTE]
> LuxDPI'yi **yalnızca resmi [GitHub Releases](https://github.com/LuxRest/LuxDPI-Releases/releases) sayfasından** indir. Farklı sitelerde paylaşılan kopyalar değiştirilmiş olabilir.

---

## 🛠️ Sorun Giderme

<details>
<summary><b>Discord "Checking for updates…" ekranında kalıyor</b></summary>

1. Genel Bakış ekranında çakışan DPI aracı uyarısı olup olmadığını kontrol et; varsa durdur ve `Onar` butonuna bas.
2. **Kayıtlar** sekmesinde `discord.com -> ... [oob]` gibi satırlar görünüyor mu bak. Görünmüyorsa korumayı başlat.
3. Kayıtlarda `tum yontemler denendi` yazıyorsa operatörünün adıyla birlikte bir [Issue](https://github.com/LuxRest/LuxDPI-Releases/issues) aç.
</details>

<details>
<summary><b>"Çakışan DPI Aracı Çalışıyor" uyarısı çıkıyor</b></summary>

GoodbyeDPI, zapret veya WinDivert sürücüsü aktif durumda. Uyarı kartındaki `Durdur & Kapat` butonunu kullan veya eski aracı tamamen kaldır (`service_remove.cmd` / `service.bat`).
</details>

<details>
<summary><b>Roblox açılmıyor veya oyuna girmiyor</b></summary>

1. **Servisler** sekmesinde `Roblox` seçeneğinin açık olduğundan emin ol ve `Uygula`ya bas.
2. Roblox istemcisini Görev Yöneticisi'nden tamamen kapatıp yeniden başlat.
3. **Kayıtlar** sekmesinde `cozulemedi` veya `hata` veren bir adres görürsen [Issue](https://github.com/LuxRest/LuxDPI-Releases/issues) açarak bildir.
</details>

<details>
<summary><b>"443 portunu başka bir program kullanıyor" hatası</b></summary>

Bilgisayarında 443 portunu dinleyen yerel bir servis (IIS, XAMPP, Apache, VMware veya bazı VPN'ler) açıktır. İlgili programı kapatıp LuxDPI'yi yeniden başlat.
</details>

<details>
<summary><b>Tarayıcıdan discord.com veya roblox.com açılmıyor</b></summary>

Tarayıcının **Güvenli DNS (DoH)** ayarı açık olduğunda bazı tarayıcılar Windows `hosts` dosyasını atlayabilir. Tarayıcı ayarlarından Güvenli DNS'i kapatıp sayfayı yenile.
</details>

<details>
<summary><b>Kaldırmak istiyorum</b></summary>

Uygulama içindeki `Kaldır` butonunu veya `LuxDPI-Setup.exe` içindeki **Kaldır** seçeneğini kullan. Tüm `hosts` satırları, Windows Hizmeti ve program dosyaları temizlenir.
</details>

---

## ❓ Sık Sorulan Sorular

**Bilgisayarımı yavaşlatır mı?**
Hayır. Boşta %0 CPU ve ~7 MB RAM kullanır; ölçümler [Performans](#performans) tablosundadır.

**Oyunlarda pingimi artırır mı?**
Hayır. VPN değildir; seçilen servisler dışındaki hiçbir trafiğe dokunmaz. Roblox oyun içi UDP trafiği doğrudan sunucuya gider.

**Roblox hesabım banlanır mı?**
LuxDPI oyun dosyalarına veya istemci belleğine müdahale etmez; yalnızca operatörün SNI kesmesini engeller.

**GoodbyeDPI / zapret'ten farkı ne?**
Onlar WinDivert sürücüsüyle tüm sistemin ağ trafiğini işler. LuxDPI sürücü kurmaz ve yalnızca seçtiğin servislere odaklanır. **İkisini aynı anda kullanma.**

**Her operatörde çalışır mı?**
6 farklı yöntemi otomatik deneyip hattına uygun olanı seçer. Çalışmayan bir operatörle karşılaşırsan operatör adını belirterek [Issue](https://github.com/LuxRest/LuxDPI-Releases/issues) açabilirsin.

---

## 🤝 Katkı

Hata bildirmek, öneride bulunmak veya geliştirmeye katkıda bulunmak için [Issue](https://github.com/LuxRest/LuxDPI-Releases/issues) veya Pull Request açabilirsin. Projeyi faydalı bulduysan ⭐ vermeyi unutma.

## ⚖️ Sorumluluk reddi

Bu proje eğitim amaçlıdır ve kişisel kullanım içindir. Kullanımından doğabilecek her türlü sorumluluk kullanıcıya aittir. Proje Discord Inc. veya Roblox Corporation ile hiçbir şekilde bağlantılı değildir.

---

© 2026 LuxRest. Tüm hakları saklıdır.
