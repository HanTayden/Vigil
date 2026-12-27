<p align="center">
  <img src="assets/banner.png" alt="Vigil — Enjeksiyonsuz Windows 11 ve 10 Masaüstü Özelleştirme Kabuğu: Glass, Classic ve Tiling Pencere Yöneticisi Düzenleri" width="100%">
</p>

<p align="center"><a href="README.md">English</a> | <b>Türkçe</b></p>

# Vigil — Enjeksiyonsuz Windows Masaüstü Kabuğu & Tiling Pencere Yöneticisi

**Windows 11 ve Windows 10 masaüstünüzü `explorer.exe`'ye dokunmadan özelleştirin ve yeniden kurun.**

Vigil, Rust ile yazılmış hızlı ve taşınabilir bir **Windows masaüstü kabuğu (desktop shell)** ve **tiling window manager (döşemeli pencere yöneticisi)** alternatifidir. Kendi panellerini, macOS tarzı dock'unu, uygulama çekmecesini, döşeme düzenini ve masaüstü widget'larını normal bir kullanıcı süreci olarak çizer; **DLL enjeksiyonu** ve **telemetri yoktur**. Geleneksel özelleştirme araçlarının aksine Windows görev çubuğu kapatılmaz, yalnızca gizlenir: **Ctrl+Q** ile ~365 ms'de geri gelir. Vigil çökerse ayrı bir **watchdog** süreci onu otomatik olarak geri getirir; son çare olarak ZIP içinde tek tıkla kurtarma sağlayan `Explorer_Kurtar.bat` vardır.

<p align="center">
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Release" src="https://img.shields.io/github/v/release/HanTayden/Vigil?include_prereleases&label=Release"></a>
  <a href="https://github.com/HanTayden/Vigil/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/HanTayden/Vigil/total?label=Downloads"></a>
  <a href="https://github.com/HanTayden/Vigil/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/HanTayden/Vigil?label=Stars"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Zero%20Injection-2ea44f">
  <img alt="Software Mode" src="https://img.shields.io/badge/Software%20Mode-0%25%20GPU-8250df">
  <img alt="Tests" src="https://img.shields.io/badge/Tests-584%20Passing-brightgreen">
</p>

- **Ultra hafif %0 GPU yazılım modu** (tiny-skia): ~55,6 MB RAM çalışma belleği, 16,3 MB özel. Akrilik saydamlık ve efektler için GPU destekli wgpu modu.
- **7 masaüstü düzeni**, **21 özel tema**, **49 masaüstü ve panel widget'ı** (22 yerleşik + 27 korumalı Lua), **7 pencere otomasyon betiği**. Bkz. [Ücretsiz ve Pro](#ücretsiz-ve-pro)
- **12,7 MB taşınabilir (portable) Windows uygulaması**: kurulum ve yönetici izni gerekmez, **telemetri yok**. Türkçe ve İngilizce arayüz.
- **584 birim test geçti**, 53/53 yerleşik öz denetim (`shell_ui.exe --self-test`)
- **Ücretsiz Windows masaüstü özelleştirme** (kapalı kaynak çekirdek): kişisel ya da ticari kullanımda bedava. İsteğe bağlı Pro ekleri çevrimdışı lisans anahtarıyla açılır.

<!-- DROP REAL SCREENSHOTS HERE: assets/screenshots/hero.png (tam masaüstü: panel + dock + widget'lar) -->

> **Durum: 0.8.0-beta.** Şimdiye dek yalnızca sadeleştirilmiş bir Windows 11 26H1 üzerinde test edildi ve dosya
> **imzasızdır**; ilk açılışta Windows SmartScreen uyarısı normaldir. **Stok Windows 10 ya da Windows 11 kullanıyorsanız
> [test raporunuz](https://github.com/HanTayden/Vigil/issues/new?template=bug_report.yml) bu proje için en değerli
> katkıdır.** İlk denemeyi görev çubuğunu
