# Test Senaryoları

**Proje:** Kampüs Etkinlik Yönetim Sistemi | **Hazırlayan:** Büşra | **Tarih:** 29.12.2026

| No | Senaryo | İlgili kayıt | Test seviyesi | Neden bu seviye? |
|---|---|---|---|---|
| TS-01 | Kontenjan dolunca kayıt engellenir | US-11, BUG-01 | Birim | Tek bir kural kontrol ediliyor: kontenjan 0 ise buton kapanır |
| TS-02 | Kayıt formundaki bilgiler veritabanına yazılır | US-01, BUG-07 | Entegrasyon | Form, PHP kodu ve veritabanı birlikte çalışmalı |
| TS-03 | Aynı QR ikinci kez okutulunca uyarı çıkar | US-17, BUG-03 | Kabul | Organizatörün göreceği sonuç kabul kriterine göre değerlendirilir |

## TS-01 Kontenjan kontrolü

1. Kontenjanı 1 olan etkinliğe kayıt olunur.
2. Etkinlik kartına tekrar bakılır.

**Beklenen sonuç:** Kontenjan 0 görünür, buton "Kontenjan Dolu" olur ve basılamaz.

## TS-02 Üye kaydı

1. Kayıt formu geçerli bilgilerle doldurulup gönderilir.
2. users tablosuna bakılır.

**Beklenen sonuç:** full_name ve email alanları dolar, şifre password_hash alanında karıştırılmış hâlde saklanır. Aynı e-postayla ikinci kayıt engellenir.

## TS-03 QR ile yoklama

1. Geçerli bir QR okutulur.
2. Aynı QR ikinci kez okutulur.

**Beklenen sonuç:** İlkinde "Yoklama alındı", ikincisinde "Bu QR daha önce okutuldu" mesajı çıkar. Tek yoklama kaydı oluşur.

## Durum

TS-01 ve TS-02 için test planı hazırdır. TS-03 ekran tasarımı üzerinden değerlendirilmiştir, QR ekranı kodlanmamıştır.

> Bu belge yapay zekâ desteğiyle hazırlanmıştır.
