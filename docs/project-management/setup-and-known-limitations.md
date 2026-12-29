# Yerel Kurulum ve Bilinen Teknik Sınırlamalar

## 1. Teknoloji ve gereksinimler

Depodaki uygulama dosyaları HTML, CSS, JavaScript, PHP ve MySQL kullanacak şekilde düzenlenmiştir. `src/config.php`, PDO üzerinden MySQL bağlantısı kurar ve aşağıdaki ortam değişkenlerini bekler:

- `DB_HOST`
- `DB_NAME`
- `DB_USER`
- `DB_PASS`

Yerel ortamda PHP CLI, PHP PDO MySQL sürücüsü ve MySQL sunucusu bulunmalıdır. Kullanılan PHP sürümünün `str_ends_with()` fonksiyonunu desteklediğini doğrulayın (PHP 8 veya üzeri).

## 2. Kaynak kodu kontrolü

Depo kök dizininden PHP sözdizimi kontrolü:

```powershell
Get-ChildItem .\src\*.php | ForEach-Object { php -l $_.FullName }
```

Kontrolün başarılı olması için her PHP dosyasındaki `declare(strict_types=1);` bildirimi, PHP açılış etiketinden sonraki ilk ifade olmalıdır. Mevcut depo snapshot'ında PHP dosyalarında bu kurala uymayan boş satır/açıklama yerleşimi bulunduğu için `php -l` kontrolü hata vermektedir. Bu hata giderilmeden PHP uç noktalarının çalıştığı kabul edilmemelidir.

## 3. Veritabanı şeması

İlk veritabanı şeması `src/veritabani.sql` dosyasındadır. MySQL ortamında dosya, proje veritabanını ve başlangıç tablolarını oluşturmak için kullanılacak şekilde hazırlanmıştır.

Örnek komut (MySQL istemcisi PATH üzerinde ise):

```bash
mysql -u root -p < src/veritabani.sql
```

**Önemli uyumsuzluk:** SQL dosyasındaki `users` tablosu `name`, `surname` ve `password` alanlarını tanımlarken `src/kayit.php` ve `src/giris.php` sorguları `full_name` ve `password_hash` alanlarını kullanmaktadır. Kayıt/giriş testinden önce ekip tek bir veri modelini seçip SQL ve PHP sorgularını aynı alan adlarına göre güncellemelidir. Parolanın hash'lenerek saklanması yaklaşımı korunmalıdır.

## 4. Veritabanı bağlantı değişkenleri

Uygulamayı çalıştıran yerel web sunucusunda `DB_HOST`, `DB_NAME`, `DB_USER` ve `DB_PASS` değişkenlerini tanımlayın. `src/config.php` bu değerleri `getenv()` ile okur. Gerçek veritabanı parolalarını kaynak koduna, README'ye veya GitHub'a yazmayın.

## 5. Yerel sunucu

PHP dosyalarının çalışması için proje `src` dizinini PHP destekli yerel bir web sunucusu üzerinden sunun. PHP'nin yerleşik geliştirme sunucusu kullanılacaksa proje kökünden şu komutla başlatılabilir:

```bash
php -S localhost:8000 -t src
```

Bu komut tek başına uygulamanın hazır/çalışır olduğunu garanti etmez. Önce PHP lint ve SQL/PHP alan uyumluluğu sorunları çözülmeli; ardından kayıt, giriş, oturum ve çıkış akışları manuel olarak test edilmelidir.

## 6. Mevcut prototipin bilinen kapsamı

- `src/app.js` etkinlik kartlarını JavaScript içinde tanımlanmış örnek verilerden üretir.
- Ana sayfadaki kayıt düğmesi mevcut sürümde demo amaçlı bir uyarı gösterir; gerçek bir etkinlik kayıt işlemi gerçekleştirdiği doğrulanmamıştır.
- Veritabanında etkinlik ve kayıt tabloları tanımlanmıştır; ancak ana sayfa etkinliklerinin bu tablolardan çekildiği mevcut `app.js` içinde görünmemektedir.
- QR bilet, etkinlik onay süreci, kontenjanlı kayıt, rapor ve PDF belge akışları için tamamlanmış uçtan uca test kanıtı bu depo snapshot'ında bulunmamaktadır.

## 7. Test kontrol listesi

Aşağıdaki testler, ilgili kod düzeltmeleri yapıldıktan sonra gerçek ortamda yürütülmeli ve sonuçları kaydedilmelidir:

- [ ] Tüm PHP dosyaları `php -l` kontrolünden geçiyor.
- [ ] Veritabanı şeması ile PHP sorgularının kullandığı alan adları eşleşiyor.
- [ ] Veritabanı bağlantısı geçerli yapılandırma ile kuruluyor.
- [ ] Geçerli kullanıcı kaydı oluşturulabiliyor.
- [ ] Aynı e-posta ile ikinci kayıt engelleniyor.
- [ ] Geçersiz parola ile giriş reddediliyor.
- [ ] Oturum açma, panel erişimi ve çıkış akışı beklenen şekilde çalışıyor.
- [ ] Yetkisiz kullanıcıların korumalı sayfalara erişimi engelleniyor.
- [ ] Etkinlik listesi veritabanından geliyorsa bu akış test ediliyor.
- [ ] Hatalı kontenjan, mükerrer kayıt ve iptal senaryoları test ediliyor.

Test kutuları, test gerçekleştirilmeden işaretlenmemelidir.
