<p align="center">
  <img src="assets/banner.png" alt="Vigil — Enjeksiyonsuz Windows Masaüstü Kabuğu: Glass, Classic ve Tiling düzenleri" width="100%">
</p>

<p align="center"><a href="README.md">English</a> | <b>Türkçe</b></p>

# Vigil — Enjeksiyonsuz Windows Masaüstü Kabuğu

**Windows masaüstünüzü `explorer.exe`'ye dokunmadan yeniden kurun.**

Vigil, Rust ile yazılmış taşınabilir bir masaüstü kabuğudur. Kendi panellerini, dock'unu, uygulama çekmecesini,
döşeme düzenini ve widget'larını normal bir kullanıcı süreci olarak çizer; DLL enjeksiyonu ve telemetri yoktur.
Windows görev çubuğu kapatılmaz, yalnızca gizlenir: **Ctrl+Q** ile ~365 ms'de geri gelir. Vigil çökerse ayrı bir
**watchdog** süreci onu geri getirir; son çare olarak ZIP içinde `Explorer_Kurtar.bat` vardır.

<p align="center">
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HanTayden/Vigil?include_prereleases&label=Release"></a>
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/HanTayden/Vigil/total?label=Downloads"></a>
  <a href="https://github.com/HanTayden/Vigil/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/HanTayden/Vigil?label=Stars"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Zero%20Injection-2ea44f">
  <img alt="Software Mode" src="https://img.shields.io/badge/Software%20Mode-0%25%20GPU-8250df">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-584%20Passing-brightgreen">
</p>

- **%0 GPU yazılım modu** (tiny-skia): ~55,6 MB çalışma belleği, 16,3 MB özel. Saydamlık için wgpu modu.
- **7 düzen**, **21 tema**, **49 widget** (22 yerleşik + 27 korumalı Lua), **7 pencere betiği**. Bkz. [Ücretsiz ve Pro](#ücretsiz-ve-pro)
- **12,7 MB taşınabilir ZIP**: kurulum ve yönetici izni gerekmez, **telemetri yok**. Türkçe ve İngilizce arayüz.
- **584 birim test geçti**, 53/53 yerleşik öz denetim (`shell_ui.exe --self-test`)
- **Kapalı kaynak çekirdek, ücretsiz kullanım**: kişisel ya da ticari. İsteğe bağlı Pro ekleri lisans anahtarıyla açılır.

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/hero.png (tam masaüstü: panel + dock + widget'lar) -->

> **Durum: 0.8.0-beta.** Şimdiye dek yalnızca sadeleştirilmiş bir Windows 11 26H1 üzerinde test edildi ve dosya
> **imzasızdır**; ilk açılışta SmartScreen uyarısı normaldir. **Stok Windows 10 ya da 11 kullanıyorsanız
> [test raporunuz](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml) bu proje için en değerli
> katkıdır.** İlk denemeyi `shell_ui.exe --keep-taskbar` ile yapın. Bkz. [Güvenlik ve Şeffaflık](#güvenlik-ve-şeffaflık).

## İndirme ve Hızlı Başlangıç

1. [Son sürümden](https://github.com/HanTayden/Vigil/releases) **`Vigil_Portable.zip`** dosyasını indirin.
2. *(Önerilir)* `SHA256SUMS.txt` ile özeti doğrulayın (aşağıda).
3. İstediğiniz klasöre açıp **`shell_ui.exe`** dosyasına çift tıklayın. Kurulum, yönetici izni ya da Visual C++
   çalışma zamanı gerekmez.
4. Windows görev çubuğunu gizlemeden denemek için: `.\shell_ui.exe --keep-taskbar`
5. Sorun olursa **`Explorer_Kurtar.bat`** dosyasına çift tıklayın ya da `shell_ui.exe --restore` çalıştırın.
   `explorer.exe` hiçbir zaman sonlandırılmaz.

**Dil:** arayüz **Türkçe ve İngilizce**dir: *Ayarlar → Genel → Dil / Language* (Sistem Varsayılanı / Türkçe /
English).

## Ücretsiz ve Pro

Vigil kişisel ya da ticari kullanımda ücretsizdir. Bazı ekler Pro lisans anahtarı ister (*Ayarlar → Lisans*; anahtar
bilgisayarınızda, internetsiz doğrulanır, hesap gerekmez).

| | Ücretsiz | Pro |
|---|---|---|
| Düzen | Tiling (BSP döşeme) | Glass, Classic / Modern, Ortalı, Yüzen Panel, Yan Dock, Minimal; sütun ve ızgara döşeme |
| Tema | 5 paket ve kendi yaptığınız ya da kurduğunuz temalar | 16 paket daha |
| Renk şeması | 2 | 3 tane daha |
| Lua widget'ı | 22 | Ağ Grafiği, Sistem Halkaları, Odak Haritası, Gökyüzü, Kur Grafiği |
| Diğer | Panel, dock, uygulama çekmecesi, Çalıştırıcı, tepsi, Genel Bakış, Vigil Files, ekran yakalama + OCR, pencere betikleri, duvar kâğıtları | Donanım sensörleri (CPU/GPU yükü, sıcaklık), gündüz/gece teması, duvar kâğıdından vurgu rengi, yüzeylere kendi resminiz, deneysel hareketler |

> **0.7'den mi geliyorsunuz?** Glass ve Classic düzenleri ile 16 tema paketi artık Pro'dur. Anahtarınız yoksa Vigil ücretsiz
> varsayılanla açılır; dosyalarınız silinmez.

## Neden Vigil?

- **Enjeksiyon yok:** başka süreçlere DLL enjekte etmez, sistem dosyalarını yamalamaz. Görev çubuğu yalnızca
  gizlenir; çıkışta, çökmede ya da kurtarma betiğiyle geri gelir.
- **Taşınabilir:** tek klasör, tek exe (statik CRT). Ayarlar `%APPDATA%\Vigil`, tema, düzen, widget ve betikler
  `Belgeler\Vigil` altında.
- **İsteğe göre hafif:** yazılım çizici (tiny-skia) modu **%0 GPU** kullanır; saydamlık ve efektler için GPU (wgpu) modu.
- **Kurcalanabilir:** düzen ve temalar düz TOML; widget'lar ve pencere betikleri korumalı Lua.
- **Güvenlik ağı:** donma ya da çökmede görev çubuğunu geri getiren watchdog süreci ve tekrarlayan hatalı
  kapanışlarda Güvenli Mod.

## Doğrulanmış Ölçümler

0.7.0-beta ile geliştiricinin makinesinde ölçüldü, 0.8.0 için yeniden ölçülmedi (sadeleştirilmiş Windows 11 26H1, Intel HD 530); sizde farklı olabilir.

| Senaryo | CPU | GPU | Bellek |
|---|---|---|---|
| Yazılım çizici (tiny-skia), boşta | — | **%0** | ~55,6 MB çalışma kümesi (16,3 MB özel) |
| GPU çizici (wgpu), Intel HD 530 | — | ~%2,2 | ~195,6 MB çalışma kümesi |
| HD/4K MP4 video duvar kâğıdı | %20–37 | ort. %10–25 (tepe %27–67) | — |

Yazılım çizicide saydamlık/akrilik yoktur. wgpu'nun boşta 0 FPS ölçümü sakin, PID süzgeçli bir yeniden ölçüm ister.

## Temel Özellikler

- Her kenarda panel ve dock (tam genişlik / içeriğe sığ / özel; otomatik gizle, yüzen, pencerelerden kaç)
- Başlat / Uygulama Çekmecesi, Çalıştırıcı (Alt+Space), Genel Bakış ve canlı önizlemeli Alt+Tab
- Kurallı döşeme pencere yönetimi ve çalışma alanları
- Masaüstünde ve panelde widget'lar (panelde tek satır özet, tıklayınca kartın tamamı), saydam widget zemini, Düzenleme Modu
- Tam ekran video ve oyunlarda kendiliğinden çekilen paneller
- Pano Geçmişi, Ekran Yakalama + OCR, ses/parlaklık OSD
- Vigil Files: sürükle-bırak, geri alma, önizleme ve Windows sağ tık menüsü olan çift panelli dosya yöneticisi
- Duvar kâğıtları: sabit, sahne, video, isteğe bağlı günün resmi
- Büyüteç, gece ışığı, imleç şemaları; tüm kısayollar değiştirilebilir

## Topluluk Temaları ve Widget'lar

Pakette **21 tema paketi**, **27 Lua widget'ı**, **7 örnek pencere betiği** ve **7 hazır düzen** var. Paylaşım
biçimleri `.vgtheme` ve `.vgwidget`; paketler yazarlarına aittir. Ayrıntı: [guide/theming-and-widgets.md](guide/theming-and-widgets.md).

## Sık Sorulanlar

| Soru | Yanıt |
|---|---|
| **İmzasız exe güvenli mi?** | v0.8.0-beta henüz kod imzası taşımıyor, SmartScreen uyarısı bu yüzden beklenen bir durum. ZIP'i `SHA256SUMS.txt` ile doğrulayın ve `shell_ui.exe --self-test` ile 53 tanılama kontrolünü kendi makinenizde görün. |
| **Keylogger mı?** | İki low-level kanca kullanır: klavye kancası yalnızca kısayollarınızı eşler, fare kancası yalnızca boş masaüstüne sağ tıklamayı algılar. Tuşlar kaydedilmez, loglanmaz, gönderilmez. Bkz. [guide/safety-and-hooks.md](guide/safety-and-hooks.md). |
| **Görev çubuğum gider mi?** | Hayır. Windows görev çubuğu yalnızca gizlenir: Ctrl+Q ile ~365 ms'de geri gelir, Vigil çökerse watchdog onu geri getirir. ZIP'teki `Explorer_Kurtar.bat` aynı işi tek tıkla yapar. |
| **Açık kaynak değilse niye kullanayım?** | Çekirdek kapalı kaynak ama kişisel ve ticari kullanımda ücretsiz (bazı ekler Pro); kancalar ve ağ davranışı belgelenmiştir. Ürettiğiniz temalar ve widget'lar açık dosyalardır ve size aittir. |

## Güvenlik ve Şeffaflık

- **SmartScreen:** imzasız dosya. Uyarı normaldir; yalnızca özet eşleşirse *Ek bilgi → Yine de çalıştır*.
- **SHA-256 doğrulama:**
  ```powershell
  (Get-FileHash .\Vigil_Portable.zip -Algorithm SHA256).Hash.ToLower()
  ```
- **Kancalar:** kendi sürecinde `WH_KEYBOARD_LL` (genel kısayollar) ve `WH_MOUSE_LL` (masaüstüne sağ tık).
  Tuşlar kaydedilmez, hiçbir yere gönderilmez.
- **Ağ / telemetri:** telemetri, analitik, otomatik güncelleme ve hesap **yok**. Ağ yalnızca `net` izinli
  widget'lar (manifestteki HTTPS sunucularıyla sınırlı), Ağ Hızı widget'ının `1.1.1.1` ping'i ve varsayılan
  olarak kapalı günün resmi duvar kâğıdı için kullanılır.
- **VirusTotal:** <!-- VIRUSTOTAL LINK: gerçek tarama bağlantısını buraya ekleyin. --> her sürüm için eklenecek.

## Bilinen Sınırlamalar

- Beta. Yalnızca sadeleştirilmiş Windows 11 26H1'de test edildi; Windows 10 ve diğer derlemeler test edilmedi.
- İmzasız; yazılım çizicide saydamlık yok; video duvar kâğıdı kaynak tüketir.
- Yönetici yetkili pencereler yönetilmez. Kapalı kaynak çekirdek: kod PR'ı kabul edilemez.

## Yol Haritası

**0.7.0-beta** → **0.8.0-beta** (şimdi: yeni düzen, tema ve widget'lar, Pro ekleri, düzeltmeler) → **0.9.0-rc** (kararlılık,
API dondurma) → **1.0.0** (kararlı sürüm).

## Topluluk

[Hata bildir](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml) ·
[Özellik iste](https://github.com/HanTayden/Vigil/issues/new?template=feature_request.yml) ·
[Vitrin](https://github.com/HanTayden/Vigil/issues/new?template=plugin_showcase.yml) ·
[Tartışmalar](https://github.com/HanTayden/Vigil/discussions)

## Lisans

Kapalı kaynaklı ücretsiz yazılım; Pro ekleri lisans anahtarı ister. Bkz. [LICENSE.md](LICENSE.md).
