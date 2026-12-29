# DORA Metrikleri

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Dilşah | **Tarih:** 29.12.2026

## Amaç
Teslimat hızını ve yayın kararlılığını takip etmek için temel DORA göstergelerini tanımlamak.

## Metrikler ve hedef yaklaşımı
| Metrik | Tanım | Mevcut yaklaşım | Hedef / not |
|---|---|---|---|
| Deployment Frequency | Üretime çıkış sıklığı | Sprint/sürüm bazlı | Düzenli ve öngörülebilir çıkış |
| Lead Time for Changes | Değişikliğin koddan üretime geçiş süresi | PR inceleme ve birleştirme süreci | Küçük PR'larla süreyi kısaltmak |
| Change Failure Rate | Üretime çıkan değişikliğin hataya/geri dönüşe yol açma oranı | Test ve kontrol listesi ile izleme | Düşük tutmak |
| Mean Time to Restore (MTTR) | Arıza sonrası normal duruma dönme süresi | Hızlı geri alma / hotfix | Mümkün olan en kısa süre |

## Varsayımlar ve kısıtlar
- Otomatik telemetri yoksa metrikler GitHub PR/commit ve release kayıtlarıyla manuel izlenir.

> Bu belge yapay zekâ desteğiyle hazırlanmış, ekip üyesi tarafından gözden geçirilmiştir.
