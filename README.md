# Koridor Savaşı — PWA paketi

Bu klasör iPhone/iPad Safari üzerinden ana ekrana eklenebilen bir web uygulaması (PWA) içerir.

## Yayına alma
PWA kurulumu için dosyaların HTTPS üzerinden sunulması gerekir. Klasörün tamamını HTTPS destekleyen bir statik site barındırıcısına yükleyin. `index.html` kök sayfada kalmalıdır.

## iPhone / iPad'e ekleme
1. Safari'de yayınlanan site adresini açın.
2. Paylaş düğmesine dokunun.
3. **Ana Ekrana Ekle** seçeneğini seçin.
4. İsterseniz **Web Uygulaması Olarak Aç** seçeneğini etkin bırakıp Ekle'ye dokunun.

İlk açılışta internet bağlantısı gerekir. Service worker oyunu ve ikonları önbelleğe aldıktan sonra oyun çevrimdışı açılabilir.

## İçerik
- `index.html`: Oyun
- `manifest.webmanifest`: PWA tanımı
- `sw.js`: Çevrimdışı önbellek
- `icons/`: Uygulama ikonları

Not: Bu paket bir iOS `.ipa` dosyası değildir; Safari üzerinden ana ekrana eklenen PWA'dır.
