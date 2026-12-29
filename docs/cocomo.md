
# COCOMO Tahmini

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Dilşah | **Tarih:** 29.12.2026

Basic COCOMO, organik mod kullanıldı. Ekip küçük ve proje bilinen teknolojilerle tasarlandığı için organik mod seçildi.

- Efor (kişi-ay) = 2,4 × KLOC^1,05
- Süre (ay) = 2,5 × Efor^0,38

| Senaryo | KLOC | Efor (kişi-ay) | Süre (ay) | Ortalama kişi |
|---|---:|---:|---:|---:|
| Depodaki mevcut kod | 0,742 | 1,75 | 3,10 | 0,57 |
| 24 hikâyenin tamamı kodlansaydı | 5 | 13,01 | 6,63 | 1,96 |

**KLOC tahmini:** Mevcut kod, `src` klasöründeki boş olmayan 742 satırdır. İkinci satırdaki 5 KLOC ölçüm değil varsayımdır: 24 hikâye × yaklaşık 200 satır.

**Yorum:** Sistemin tamamını kodlamak dört haftalık bir projeye sığmazdı. Bu yüzden ağırlık proje yönetimi, tasarım ve küçük bir prototipe verildi. COCOMO küçük projelerde kaba sonuç verir.

> Bu belge yapay zekâ desteğiyle hazırlanmış, ekip üyesi tarafından gözden geçirilmiştir.
