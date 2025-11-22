# İnnoSync - Project Structure

Bu proje `index.html` içindeki inline CSS ve JS kodlarını ayrıştırarak profesyonel bir proje dizini haline getirir.

Dizin yapısı:

- `index.html` - Güncellenmiş HTML, external CSS/JS referanslı
- `css/style.css` - Tüm stiller
- `js/tailwind-config.js` - Tailwind yapılandırması
- `js/app.js` - Uygulama JavaScript'i (parçacıklar ve smooth scroll)
- `assets/` - Resimler/diğer varlıklar için boş klasör

Yerel olarak tarayıcıda açmak için:

```bash
# Proje dizinine gidin
cd /Users/beyzaceneli/Desktop/Innosync
# Basitçe index.html'i çift tıklayıp tarayıcıda açabilirsiniz
open index.html
```

Notlar:
- Tailwind CDN kullanılıyor; offline geliştirme veya üretim için Tailwind'i build sürecine almak önerilir.
- Eklemek istediğiniz varlıklar için `assets/` klasörünü kullanın.
