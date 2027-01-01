# homepapers-privacy

Homepapers (eski adıyla CepArşiv) Android uygulamasının (`com.seustudios.ceparsiv`) gizlilik politikası, KVKK aydınlatma metni ve kullanım koşulları (Türkçe ve İngilizce). Geliştirici/yayıncı: SEU Studios.

## Amaç

Google Play Console'daki gizlilik politikası adresi bu depodan yayınlanır. Kökteki `index.html` gizlilik politikasıdır; `kvkk/` ve `terms/` öteki iki belge, `en/` İngilizceleridir. Sayfalarda geliştiricinin adı yazdığı için `noindex` etiketi vardır.

## Yayın adresi

Sayfalar şu adreste yayındadır:

<https://seustudios.com/homepapers-privacy/> (eski adres `seustudios.com/ceparsiv-privacy/` ve `madebyseu.github.io/ceparsiv-privacy/` buraya yönlenir)


## GitHub Pages ile yayınlama

1. GitHub'da depo ayarlarını açın: **Settings → Pages**.
2. **Source** olarak **Deploy from a branch** seçin.
3. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydedin.
4. Yayın tamamlandıktan sonra yukarıdaki adresi kontrol edin.

Site GitHub Pages'in Jekyll derlemesiyle yayınlanır. `index.html` ve `assets/` dosyalarında front matter olmadığından Jekyll bunları olduğu gibi kopyalar. `_config.yml` içindeki `exclude` listesi bu README dosyasını yayındaki siteden çıkarır; README yalnız GitHub depo sayfasında görünür.

## Teknoloji

- Saf HTML5 ve CSS
- JavaScript, harici font, CDN, analitik, reklam veya izleme kodu yoktur
- Sistem fontları ve responsive (mobil uyumlu) tek sütun yerleşim

## Dosya yapısı

```text
.
├── index.html          # Gizlilik politikası (TR)
├── kvkk/index.html     # KVKK aydınlatma metni (TR)
├── terms/index.html    # Kullanım koşulları (TR)
├── en/                 # Aynı üç sayfanın İngilizcesi
├── assets/             # Stil ve simge
├── _config.yml         # Jekyll ayarı: README.md siteye konmaz
└── README.md
```

## Yerel önizleme

`index.html` dosyasını doğrudan tarayıcıda açabilirsiniz. Alternatif olarak depo kökünde basit bir yerel sunucu başlatabilirsiniz:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda <http://localhost:8000/> adresini açın.

## İletişim

madebyseu@gmail.com
