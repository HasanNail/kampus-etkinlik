# Risk Kaydı (Risk Register)

Bu belge, Kampüs Etkinlik projesi için başlangıç risk listesidir. Olasılık ve etki puanları ilk nitel değerlendirmedir; ekip tarafından gözden geçirilmeli ve gerçek durumla güncellenmelidir. Bir riskin listelenmesi, olayın mutlaka gerçekleştiği anlamına gelmez.

## Puanlama

- Olasılık: Düşük / Orta / Yüksek
- Etki: Düşük / Orta / Yüksek
- Risk sahibi: İlgili işi yürüten ekip üyesi veya ekip rolü; isim ataması ekipçe yapılır.

## Riskler

| ID | Risk | Olasılık | Etki | Azaltma / müdahale | Takip sahibi |
|---|---|---|---|---|---|
| R-01 | PHP dosyalarındaki strict-types yerleşimi nedeniyle sözdizimi kontrolünün başarısız olması | Yüksek | Yüksek | PHP dosyalarını düzeltmek, `php -l` kontrolünü her değişiklikten sonra çalıştırmak | Geliştirici(ler) |
| R-02 | SQL şeması ile kayıt/giriş sorgularındaki kullanıcı alanlarının uyuşmaması | Yüksek | Yüksek | Tek bir veri modeli belirlemek; SQL ve PHP sorgularını birlikte güncellemek; kayıt/giriş testi yapmak | Geliştirici(ler) |
| R-03 | Ana sayfadaki örnek etkinlik verileri ile gerçek veritabanı akışının karıştırılması | Orta | Yüksek | Demo veriyi açıkça etiketlemek; veritabanı entegrasyonunu ayrıca test etmek | Geliştirici(ler) |
| R-04 | Gerçek veritabanı erişim bilgilerinin depoya eklenmesi | Orta | Yüksek | Ortam değişkenleri kullanmak; sırları commit etmemek; yanlışlıkla eklenen sırları döndürmek | Depo sorumlusu |
| R-05 | Sprint belgelerindeki taslak/örnek kayıtların doğrulanmış toplantı veya sonuç gibi sunulması | Orta | Yüksek | Standup, Review ve metrikleri ekip kayıtları ve Jira ile doğrulamak | Scrum Master / ekip |
| R-06 | PR incelemesi ve bireysel katkı kanıtlarının teslim öncesinde eksik kalması | Orta | Yüksek | Branch/PR planı oluşturmak; her PR'a farklı bir ekip üyesinden gerçek inceleme istemek; commit author bilgisini kontrol etmek | Depo sorumlusu / ekip |
| R-07 | Zaman kısıtları nedeniyle test ve dokümantasyon işlerinin son ana kalması | Orta | Orta | Küçük iş paketleri, sorumlu ve hedef tarih belirlemek; Jira'da görünür takip | Product Owner / ekip |

## Gözden geçirme

Risk kaydı Sprint Review veya ekip planlama görüşmelerinde gözden geçirilmelidir. Her güncellemede tarih, değişiklik nedeni, durum ve sorumlu kaydedilmelidir. Risk gerçekleşirse ilgili Jira Bug/Issue kaydı açılmalı; risk satırı olayın mevcut durumunu yansıtacak şekilde güncellenmelidir.

## Onay

Bu liste başlangıç risk kaydıdır. Risk sahipleri ve puanlar ekip tarafından gözden geçirilip onaylandıktan sonra nihai kabul edilmiş kayıt olarak kullanılmalıdır.
