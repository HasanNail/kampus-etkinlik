# Mimari Özet

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Dilşah | **Tarih:** 29.12.2026

## Amaç
Sistemin temel bileşenlerini, veri akışını ve entegrasyon noktalarını tek sayfada özetlemek.

## Bileşenler
| Katman / bileşen | Sorumluluk | Not |
|---|---|---|
| İstemci (Web / Mobil) | Etkinlik listeleme, kayıt, bildirim ekranları | Duyarlı arayüz |
| Uygulama / API katmanı | Kimlik doğrulama, etkinlik/kontenjan iş kuralları | Yetki ve doğrulama kontrolleri |
| Veri katmanı | Kullanıcı, etkinlik, kayıt ve log kayıtları | Yedekleme ve tutarlılık |
| Dış servisler | E-posta / anlık bildirim ve takvim/paylaşım | Hata toleranslı çağrı |

## Güvenlik ve operasyon notları
- Hassas erişim anahtarları depoya commit edilmez.
- Kritik kayıt ve kontenjan işlemleri sunucu tarafında doğrulanır.

> Bu belge yapay zekâ desteğiyle hazırlanmış, ekip üyesi tarafından gözden geçirilmiştir.
