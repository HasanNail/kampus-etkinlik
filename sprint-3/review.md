# Sprint 3 - Sprint Review

## 1. Sprint Bilgileri

- Proje: Kampüs Etkinlik Yönetim Sistemi
- Takım: 404 NOT FOUND ERROR
- Sprint: 3
- Tarih: 02.12.2026 - 08.12.2026
- Product Owner: Adem
- Scrum Master: Büşra
- Planlanan İş Yükü: 18 SP

## 2. Sprint Hedefi

Sprint 3'ün hedefi; etkinlik düzenleme ve iptal işlemlerinin yönetilmesi, öğrencilere kişiye özel QR bilet sağlanması ve organizatörlerin QR kod üzerinden yoklama alabilmesidir.

Ayrıca PO/SM rol rotasyonu ve konfigürasyon yönetimi süreçleri yürütülmüştür.

**Sprint hedefinin gerçekleşme durumu:** Hedefe sprint tarihleri içinde ulaşıldığı Jira kayıtlarıyla doğrulanamıyor. İşler sonradan kapatıldı.

## 3. Story Değerlendirmesi

| Story | Jira | Açıklama | SP | Tamamlanma |
|---|---|---|---:|---|
| US-05 | KET-17 | Etkinlik düzenleme ve iptal | 5 | 18.12.2026 |
| US-16 | KET-18 | Kişiye özel QR bilet | 5 | 16.12.2026 |
| US-17 | KET-19 | QR ile yoklama | 8 | 18.12.2026 |
| **Toplam** | | | **18 SP** | |

Tarihler Jira'daki tamamlanma tarihleridir. İşlerin tamamı 08.12.2026 tarihinde biten sprintten sonra kapatıldı. Bu yüzden sprint içinde tamamlandığı doğrulanabilen puan yoktur. Hikâyeler Jira'da şu anda Sprint 5 altında görünmektedir.

"Tamamlandı" ifadesi, hikâyenin Jira'da kapatıldığını gösterir. İlgili özelliğin çalışan yazılım olarak teslim edildiği anlamına gelmez.

## 4. Tamamlanmayan İşler

Planlanan işler sprint süresi içinde Jira'da kapatılmadı, sonradan tamamlandı olarak işlendi. Temel neden, Jira kayıtlarının sprint sırasında güncellenmemesidir.

## 5. Demo ve Gösterim Notları

Sprint Review sırasında aşağıdaki süreçler değerlendirilecektir:

- Etkinlik tarih ve yer bilgilerinin düzenlenmesi.
- Etkinlik iptal işlemi ve iptal etiketinin gösterilmesi.
- Kayıt sonrası kişiye özel QR bilet oluşturulması.
- Geçerli QR okutulduğunda yeşil onay gösterilmesi.
- Aynı QR ikinci kez okutulduğunda uyarı verilmesi.
- Yoklama saatinin kaydedilmesi.

## 6. Kalite Güvence ve Test Değerlendirmesi

| Test | Beklenen Sonuç |
|---|---|
| Etkinlik tarihi değişikliği | Kayıtlı katılımcılara bildirim gönderilmesi |
| Etkinlik iptali | Etkinliğin "İptal" etiketiyle gösterilmesi |
| Benzersiz QR oluşturma | Her kayıt için farklı QR üretilmesi |
| İptal edilen kayıt | QR kodun geçersiz olması |
| İlk QR okutma | Geçerli katılım onayı gösterilmesi |
| Aynı QR'ın tekrar okutulması | İkinci yoklamanın engellenmesi ve uyarı gösterilmesi |
| Yoklama saati | Katılım zamanının kaydedilmesi |

Bu maddeler planlanan test senaryolarıdır. Depoda çalıştırılmış test sonucu kaydı yoktur.

## 7. Bug Takibi

Sprint 3 kapsamında özellikle aşağıdaki hata senaryosu kontrol edilmelidir:

- BUG-03 / US-17: Aynı QR iki kez okutulunca çift yoklama oluşması.
- Öncelik: Highest.

Bug'ın güncel durumu, çözüm PR'ı ve test sonucu Jira/GitHub kayıtlarından doğrulanacaktır.

## 8. Rol Rotasyonu ve Konfigürasyon Yönetimi

Sprint 3 başında rol değişimi gerçekleştirilmiştir:

- Product Owner: Dilşah → Adem
- Scrum Master: Hasan Nail → Büşra

Konfigürasyon yönetimi kapsamında GitHub branch yapısı, PR incelemeleri ve doküman sürüm takibi değerlendirilmiştir.

## 9. Sprint Metrikleri

- Planlanan: 18 SP
- Sprint tarihleri içinde tamamlandığı doğrulanan: 0 SP
- Sonradan Jira'da kapatılan: 18 SP
- Hata kayıtları: BUG-03 (US-17, çift yoklama) 29.12.2026'da kapatıldı. Çözüm ekran tasarımı olarak PR #6 ile gönderildi.

## 10. Paydaş Geri Bildirimleri

Bu sprint için depoda yazılı bir paydaş geri bildirimi kaydı yoktur. Sonraki projelerde geri bildirimlerin toplantı günü yazılması kararlaştırılmalıdır.

## 11. Ekler

- Jira Sprint Board ekran görüntüsü
- Jira Sprint Report ekran görüntüsü
- Jira Burndown Chart ekran görüntüsü
- GitHub Pull Request bağlantıları
- QR test senaryoları ve sonuçları

## 12. Genel Değerlendirme

Sprint 3, sistemin katılım doğrulama süreçlerine odaklanmıştır. Kişiye özel QR bilet ve QR ile yoklama süreçleri, etkinlik düzenleme ve iptal işlemleriyle birlikte değerlendirilmiştir.

Sprint başarısı, tamamlanan Story Point değerleri, kabul kriterleri ve test sonuçları doğrultusunda belirlenecektir.

> Bu belge 29.12.2026'da Jira kayıtlarına göre güncellendi. Güncellemede yapay zekâ desteği kullanıldı.
