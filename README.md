# Arapça Kelimeler

Miftahu’l-Arabiyye A2, 1, 2, 3, 4 ve 5. üniteler için telefona kurulabilen kelime kartları, slayt, eşleştirme ve quiz uygulaması.

## Üniteler

- **1. Ünite (الأسكيمو):** Eskimolar ve Bedeviler, seyahat ve hobiler, şehirde yerler, yön ve konum
- **2. Ünite (المناخ):** iklim ve hava, coğrafya, takvim ve zaman, sıra sayıları, karşılaştırma, ders notları
- **3. Ünite (الحضارات)**, **4. Ünite (الهوايات)**, **5. Ünite (التسوق)**

## GitHub’a yükleme

1. GitHub’da yeni bir depo (repository) oluştur, örneğin `iklim-kartlari`.
2. Bu klasördeki dosyaların hepsini depoya yükle. Simgeler (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`) diğer dosyalarla aynı yerde durmalı.
3. Deponun **Settings → Pages** bölümünde “Branch” olarak `main` ve `/ (root)` seçip kaydet.
4. Bir iki dakika sonra uygulama şu adreste açılır: `https://KULLANICI-ADIN.github.io/iklim-kartlari/`

## Telefona kurma

- **Android (Chrome):** Adresi aç, menüden “Uygulamayı yükle” veya “Ana ekrana ekle”yi seç.
- **iPhone (Safari):** Adresi aç, Paylaş düğmesine dokun, “Ana Ekrana Ekle”yi seç.

İlk açılıştan sonra uygulama internetsiz de çalışır.

## Dosyalar

- `index.html`: uygulamanın kendisi (kartlar, slayt, eşleştirme ve quiz)
- `manifest.webmanifest`: uygulama adı, simgesi ve renkleri
- `sw.js`: internetsiz çalışmayı sağlayan dosya
- `icon-*.png`, `apple-touch-icon.png`: uygulama simgeleri

Kelimeleri değiştirmek istersen `index.html` içindeki `RAW` ile başlayan listeleri düzenleyebilirsin. Değişiklikten sonra `sw.js` dosyasındaki `iklim-kartlari-v40` adındaki sayıyı bir artırırsan (`v41` gibi) telefondaki eski sürüm kendiliğinden yenilenir.
