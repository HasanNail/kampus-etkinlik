# Güvenlik ve Uyumluluk

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Dilşah | **Tarih:** 29.12.2026

## Amaç
Kullanıcı verilerinin korunması, erişim yetkilerinin sınırlandırılması ve kurumsal/yasal gereksinimlerle uyumu tanımlamak.

## Temel kontroller
| Alan | Kontrol / gereksinim | Sorumlu |
|---|---|---|
| Kimlik ve yetkilendirme | Rol bazlı erişim, oturum güvenliği | Backend / Ekip |
| Veri gizliliği | Yalnızca gerekli kişisel verinin toplanması, maskeleme/log hijyeni | Ekip |
| Sır yönetimi | API anahtarları ve gizli bilgilerin depoya girilmemesi | Geliştirici |
| Denetim izi | Kritik işlem ve onay kayıtlarının tutulması | Sistem / Ekip |

## Varsayımlar ve kısıtlar
- Üniversite içi politika ve KVKK kapsamındaki detaylar dağıtım öncesi hukuk/birim onayıyla netleştirilir.

> Bu belge yapay zekâ desteğiyle hazırlanmış, ekip üyesi tarafından gözden geçirilmiştir.
