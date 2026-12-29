# Risk Analizi

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Dilşah | **Tarih:** 29.12.2026

## Amaç
Proje teslimini, sistem kararlılığını ve kullanıcı deneyimini etkileyebilecek başlıca riskleri ve önlemleri tanımlamak.

## Risk matrisi
| Risk | Olasılık | Etki | Öncelik | Önlem / aksiyon |
|---|---|---|---|---|
| Yoğun etkinlik anında kayıt/kontenjan çakışması | Orta | Yüksek | Yüksek | Kilit/atomik kontrol ve kuyruk/doğrulama testi |
| Doküman ve PR kapsamının dağılması | Düşük | Orta | Orta | Tek dal (`patch-1`) üzerinden kontrol listesiyle ilerleme |
| Üçüncü parti servis/bildirim gecikmesi | Orta | Orta | Orta | Hata yakalama, yeniden deneme ve kullanıcı bilgilendirmesi |
| Yetki/erişim kısıtı veya yanlış dal commit'i | Düşük | Yüksek | Orta | Commit öncesi dal ve dosya yolu kontrolü |

## Varsayımlar ve kısıtlar
- Olasılık ve etki puanları mevcut proje aşamasına göre nitel olarak değerlendirilmiştir.

> Bu belge yapay zekâ desteğiyle hazırlanmış, ekip üyesi tarafından gözden geçirilmiştir.
