# Keskin Long — Güncelleme Kanalı

Bu depo, **Keskin Long** masaüstü uygulamasının otomatik güncelleme kanalıdır.

- Uygulama, açılışta ve açık kaldığı sürece belirli aralıklarla
  `releases/latest/download/manifest.json` adresini kontrol eder.
- Yeni sürüm varsa paketi arka planda indirir, **SHA-256** ile doğrular ve
  uygulama kapanırken kendini günceller.
- Kullanıcıların yeniden kurulum yapmasına gerek yoktur.

## Kurulum

Releases bölümündeki `KeskinLong-Setup-<sürüm>.exe` dosyasını indirip çalıştırın.
Kurulum; WebView2, Ollama ve makineye uygun modeli otomatik hazırlar.

## Sürümler

Her sürümde şu dosyalar yayınlanır:

| Dosya | Açıklama |
|---|---|
| `manifest.json` | Sürüm bilgisi ve SHA-256 özeti |
| `keskin-long-<sürüm>.zip` | Otomatik güncelleme paketi |
| `KeskinLong-Setup-<sürüm>.exe` | Yeni kurulumlar için kurulum paketi |

## Yayınlama (geliştirici)

```bat
set GH_TOKEN=github_pat_...
python scripts\release.py --github --notes "Yeni özellikler, düzeltmeler"
```
