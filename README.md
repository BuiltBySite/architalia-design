# Architalia Design — Web Sitesi

Dubai merkezli Architalia Design için hazırlanmış, tek sayfalık (one-page) lüks mimari tasarım web sitesi.

Ana sayfadaki hero bölümünde, Apple ürün sayfalarındaki gibi **scroll-driven image sequence** tekniği kullanılır: sayfa aşağı kaydırıldıkça gece aydınlatmalı villa videosu kare kare ilerler, yukarı kaydırıldığında geri sarar.

## Özellikler

- Canvas üzerine çizilen kare dizisi, GSAP ScrollTrigger ile kaydırmaya bağlı (scrub) ve pinlenmiş hero
- GSAP yüklenemezse otomatik devreye giren yerleşik kaydırma modu
- Yüzdelik göstergeli önyükleme ekranı
- Görüntü oranını koruyan, minimum kırpmalı ölçeklendirme (esneme yok)
- Mobil uyumlu: telefonlarda hafif kare seti, masaüstünde Full HD kareler
- `prefers-reduced-motion` açıksa animasyon yerine sabit kare
- Bölümler: Ana Sayfa, Hakkımızda, Hizmetler, Projeler, İletişim
- Animasyonlu WhatsApp iletişim düğmesi
- Harici kurulum gerektirmez; saf HTML, CSS ve JavaScript

## Dosya yapısı

```
index.html   Sitenin tamamı (CSS, JS, logo, hafif kare seti ve fotoğraflar gömülü)
frames/      Masaüstü için 1080p kareler (WebP); büyük ekranlarda otomatik yüklenir
```

`index.html` tek başına da çalışır. `frames/` klasörü yanında olduğunda masaüstünde görüntü kalitesi Full HD'ye yükselir.

## Yayınlama

**GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, klasör: `/ (root)` → Save. Site birkaç dakika içinde `https://<kullanıcı-adı>.github.io/architalia-design/` adresinde yayınlanır.

**Paylaşımlı hosting:** `index.html` ve `frames/` klasörünü birlikte sunucunun kök dizinine yükleyin.

## İletişim

- WhatsApp: +90 539 917 54 89
- Konum: Dubai, Birleşik Arap Emirlikleri
