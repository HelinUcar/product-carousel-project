# e-bebek Ürün Carousel'i

[e-bebek.com](https://www.e-bebek.com) ana sayfasına "Beğenebileceğinizi Düşündüklerimiz" başlıklı kaydırmalı bir ürün bölümü ekleyen tek dosyalık bir betik. HTML, CSS ve davranışın tamamı `script.js` içinde. Çalışma amaçlı hazırlandı; e-bebek ile resmi bir bağlantısı yoktur.

![e-bebek ana sayfasında çalışan carousel: fiyatlar, indirim oranı ve favori düğmeleri](docs/carousel.png)

## Deneyin

1. Bilgisayarda [www.e-bebek.com](https://www.e-bebek.com) ana sayfasını açın.
2. `F12` ile geliştirici araçlarını açıp **Console** sekmesine geçin.
3. [`script.js`](script.js) içeriğini yapıştırıp Enter'a basın ve sayfayı biraz aşağı kaydırın.

Değişiklik yalnızca sizin tarayıcınızda görünür, sayfayı yenileyince kaybolur.

## Özellikler

- Ürünleri [products.json](https://gist.githubusercontent.com/sevindi/8bcbde9f02c1d4abe112809c974e1f49/raw/9bf93b58df623a9b16f1db721cd0a7a539296cf0/products.json) adresinden alır, 24 saat `localStorage`'da saklar.
- İndirimli ürünlerde eski fiyatı ve indirim oranını gösterir.
- Favoriler `localStorage`'da tutulur, sayfa yenilense de kaybolmaz.
- Oklarla ya da dokunmatik ekranda kaydırarak birer ürün ilerler.
- Genişliğe göre 5, 4, 3 ya da 2 ürün gösterir.
- Karta tıklayınca ürün yeni sekmede açılır.
- Yalnızca ana sayfada çalışır; başka sayfada konsola `wrong page` yazar.

Rozetler, yıldızlar ve "internete özel" etiketi ürün verisinde olmadığı için rastgele üretilir. "Sepete Ekle" düğmesi sepete eklemez, ürün sayfasını açar. Ürün listesi sabit bir örnek olduğu için bazı görseller artık e-bebek'te bulunmuyor.

## Teknik notlar

- JavaScript ve jQuery. Sayfada jQuery yoksa betik kendisi yükler; başka kütüphane kullanılmaz.

| `localStorage` anahtarı | İçerik |
| --- | --- |
| `ebebekCarouselProducts` | Ürün listesi ve sona erme zamanı |
| `ebebekFavorites` | Favori ürünlerin kimlikleri |
