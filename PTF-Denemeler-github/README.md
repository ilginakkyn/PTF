# Türkiye VPP / toplayıcılık ve PTF analizi

EPİAŞ Şeffaflık Platformu'nun saatlik verisiyle (2016 – Ekim 2026) Türkiye elektrik piyasası: güneşin fiyata etkisi,
gün öncesi fiyat (PTF) tahmini, toplayıcı (sanal santral) portföyü, batarya ve 2035 senaryoları.

| | Bağlantı |
|---|---|
| Web sitesi ve etkileşimli pano | https://ilginakkyn.github.io/PTF-Denemeler/ (kurulum: aşağıda) |
| Colab defteri | [Colab'da aç](https://colab.research.google.com/github/ilginakkyn/PTF-Denemeler/blob/main/PTF_arz_talep_analizi%20(3).ipynb) |
| Veri tabloları (CSV) | [`docs/analiz/data/`](docs/analiz/data) |

> Bu sayfadaki tüm grafikler GitHub'da doğrudan görünür. Etkileşimli pano için siteyi aç (aşağıda **Siteyi yayımlamak**).

## Ana bulgular

| | |
|---|---|
| Güneş öğle fiyatını düşürüyor | Öğle fiyatı / yıllık ortalama: 2016'da 1.14 → 2026'da 0.49. Sıfır fiyatlı saat: 2025'te 87, 2026'da (28 Ekim'e kadar) 449 |
| Fiyat tahmini | Ortalama hata 7.70 $/MWh; naif yöntemden %28 iyi, açık kaynak Puant ile aynı seviye |
| Toplayıcı | 40 dağınık GES: dengesizlik hacmi yaklaşık %37 azalır (duyarlılık %21–47); 10–20 tesisten sonra doyar |
| Batarya | Yalnız arbitraj ~28 bin $/MW/yıl, 180 $/kWh capex ile geri ödemez; PFK ile ~362 bin $/MW/yıl, ama PFK pazarı küçük |
| 2035 (120 GW rüzgâr+güneş) | GES yakalama 0.34, 2.516 sıfır fiyatlı saat, 12.5 TWh kısıntı; 20 GW / 4 saat depolamayla yakalama 0.58, kısıntı 4.3 TWh |

## 1. Güneş öğle fiyatını çökertti

![Saatlik fiyat profili](docs/img/01_ordek_egrisi.png)

![Yıllık özet](docs/img/02_yillik.png)

## 2. PTF tahmini

LightGBM + Ridge topluluğu; fiyat geçmişi, TEİAŞ yük tahmini ve takvim değişkenleriyle. Test: 2 yıllık walk-forward.

![Tahmin hatası](docs/img/03_tahmin_hatasi.png)

## 3. Toplayıcılık

![Toplayıcı](docs/img/04_toplayici.png)

## 4. Batarya

![Batarya](docs/img/05_batarya.png)

## 5. 2026–2035 senaryoları: kötü / baz / iyi

3 senaryo × 10 hava yılı = 300 simülasyon.

![Senaryo yolları](docs/img/06_senaryo_yollari.png)

| Senaryo | 2030 PTF medyan ($/MWh) | 2035 PTF medyan ($/MWh) |
|---|---|---|
| Kötü | 102 | 109 |
| Baz | 52 | 54 |
| İyi | 39 | 32 |

### 2035: arz hızı ve depolama

![2035 depolama](docs/img/07_2035_depolama.png)

### Stres haftaları (2030)

Baz sistemde karşılanamayan yük yoktur. Kötü sistemde zirve açığı 9–22 GW'dır; +2 GW esneklik karşılanamayan enerjiyi yalnız %6–15 azaltır.

![Stres](docs/img/08_stres_haftalari.png)

## Siteyi yayımlamak (GitHub Pages)

1. Dosyaları `PTF-Denemeler` deposuna yükle (depo public olmalı; `docs/` klasörü, `README.md` ve `LICENSE` ana dizine).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, klasör: `/docs` → Save**.
3. Birkaç dakika sonra site `https://ilginakkyn.github.io/PTF-Denemeler/` adresinde açılır.

`docs/analiz/index.html` verileri içinde taşır; Pages'ta da, indirip çift tıklayarak da (internet bağlantısıyla) açılır.

## Sınırlar

Fiyat modeli hava ve hidroloji kullanmıyor. 2035 modeli maliyet bazlı ve gün içi fiyat farkını düşük gösteriyor; gerçek güneş yamyamlığı daha sert olabilir. 15 dakikalık SMF kullanılmadı. Toplayıcıdaki yerel hata parametreleri varsayımdır. Senaryo sonuçları tahmin değil, "yeni esnek kapasite eklenmezse" çerçevesinde koşullu hesaplardır.

## Veri ve lisans

- EPİAŞ Şeffaflık Platformu verisi kamuya açıktır; kaynak gösterilerek kullanılır.
- Tüketim ve hava verisi: R. Çetin, M. Sağlam, A. Oğuz, CC BY 4.0 (Open-Meteo / ERA5, Copernicus; TÜİK). github.com/ahalikoguz/turkiye-electricity-demand-forecasting
- Puant tahminleri: E. Tunalı, MIT. github.com/emrtunali/puant
- Kod ve grafikler: MIT (`LICENSE`).

Bu bir araştırma çalışmasıdır; yatırım tavsiyesi değildir.
