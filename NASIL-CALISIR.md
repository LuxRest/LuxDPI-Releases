# Solem LuxDPI — Teknik Mimari

Bu belge, **Solem LuxDPI**'ın arka planda bağlantıları nasıl işlediğini ve sistem üzerinde neleri yönettiğini özetler.

## 1. Yönlendirme Katmanı

- Uygulama, yalnızca kullanıcının seçtiği platformların (Discord, Roblox, Gofile, Bitly, Kick vb.) ve özel olarak eklediği alan adlarının adreslerini Windows `hosts` dosyasına (`127.0.0.1`) yazar.
- Değişiklikten önce mevcut `hosts` dosyasının yedeği `hosts.luxdpi.bak` olarak alınır ve *Ayarlar → Hız & Teşhis* altından istenildiğinde geri yüklenebilir.
- Seçilmeyen hiçbir web sitesi, oyun sunucusu veya uygulama bu yönlendirmeye dahil edilmez.

## 2. Yerel Windows Hizmeti (`LuxDPI`)

- `LuxDPI.exe --service` komutuyla Windows Hizmet Kontrol Yöneticisi (`services.msc`) altında **`LuxDPI - Solem DPI Koruma Hizmeti`** olarak çalışır.
- `127.0.0.1:443` adresini dinler; bağlantı gelmedikçe CPU tüketmez.
- Beklenmedik bir hata durumunda Windows hizmet kurtarma ilkesi 5 saniye içinde hizmeti otomatik yeniden başlatır.

## 3. Şifreli DNS (DoH) ve Paket Bölme

1. Gelen TLS bağlantısının `ClientHello` başlığından hedef alan adı (SNI) okunur.
2. Yalnızca izin verilen servis listesi veya `luxdpi-custom.txt` içindeki alan adları kabul edilir; açık proxy olarak kullanılamaz.
3. Hedef sunucunun gerçek IP adresi, seçilen birincil DoH sağlayıcısı üzerinden (`Cloudflare 1.1.1.1`, `Google 8.8.8.8` veya `AdGuard 94.140.14.140`) RFC 8484 formatında çözümlenir ve yerel ağ IP'leri reddedilir.
4. `ClientHello` paketi 6 yöntemden (`oob`, `oob2`, `tlsrec`, `recfrag`, `multi`, `frag`) aktif olanıyla bölünür; şifreli trafik çözülmez veya değiştirilmez.

## 4. Kurulum ve Kaldırma

- **Kurulum (`LuxDPI-Setup.exe`):** Uygulamayı `Program Files\LuxDPI` altına kurar, kısayolları ve `Program Ekle/Kaldır` kaydını oluşturur, seçili servisleri `--install` ile anında etkinleştirir.
- **Kaldırma:** `LuxDPI` Windows Hizmetini durdurup siler, `hosts` bloğunu temizler, kısayolları ve kayıt defteri girdisini kaldırır.
