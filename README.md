# Ev Gideri Sankey Grafiği — GitHub Pages Kurulumu

Bu klasörde tek bir dosya var: **`index.html`**. GitHub Pages otomatik
olarak `index.html` dosyasını ana sayfa olarak açar, bu yüzden dosya adını
değiştirmene gerek yok.

## 1) GitHub'da repo oluştur

1. https://github.com adresine git, sağ üstten **+ → New repository**
2. Repo adı: örneğin `sankey-butce` (istediğin adı verebilirsin)
3. **Public** seç (Pages ücretsiz kullanım için repo public olmalı)
4. **Create repository**

## 2) Dosyaları yükle

1. Yeni açılan repo sayfasında **Add file → Upload files** butonuna tıkla
2. Aşağıdaki dosyaların **hepsini** aynı anda sürükle-bırak ile yükle (hepsi
   aynı klasörde, yan yana olmalı — alt klasör oluşturma):
   - `index.html`
   - `manifest.json`
   - `favicon-32.png`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. Alt kısımda **Commit changes** butonuna bas

## 3) GitHub Pages'i aç

1. Repo içinde üst menüden **Settings** sekmesine git
2. Sol menüden **Pages** sekmesine tıkla
3. **Build and deployment → Source** kısmında **Deploy from a branch** seçili olsun
4. **Branch** kısmından `main` seç, klasör olarak `/ (root)` seç
5. **Save** butonuna bas

## 4) Siteyi aç

1-2 dakika bekledikten sonra sayfayı yenile, üstte şöyle bir adres
göreceksin:

```
https://KULLANICI_ADIN.github.io/sankey-butce/
```

Bu adresi tarayıcıda aç — çalışıyor olmalı.

## 5) Telefona ekle

- **Android (Chrome):** Adresi aç → sağ üstteki ⋮ menü → **"Ana ekrana ekle"**
- **iPhone (Safari):** Adresi aç → alttaki paylaş ikonu → **"Ana Ekrana Ekle"**

Böylece telefonunda **BudgetFluss** ismiyle ve akış logosuyla normal bir
uygulama simgesi gibi görünür.

## Önemli notlar

- **Veriler cihaza/tarayıcıya özeldir.** Girdiğin gelir/gider verileri
  sadece kullandığın telefon + tarayıcıda saklanır (localStorage).
  Bilgisayarda aynı linki açarsan farklı/boş bir liste görürsün — otomatik
  senkronizasyon yoktur.
- **Aynı tarayıcıyı kullan.** Telefonda hep Chrome (ya da hep Safari)
  kullanırsan veriler kalıcı olur. Farklı tarayıcıya geçersen veriler
  görünmez (silinmiş değil, sadece o tarayıcıda yok).
- Gelir/gider isim ve tutarları sıfırlanmış durumda (Maaş 1, Maaş 2,
  Kira, vs. hepsi 0 €) — indiren herkes kendi verilerini girip
  kullanabilir.
- Sayfayı güncellemek istersen (örneğin görünümde değişiklik), GitHub'da
  `index.html` dosyasını düzenleyip commit etmen yeterli; Pages otomatik
  günceller.
