# Gizlilik Politikası — Ne Pişirsem

**Son güncelleme:** 30 Nisan 2026

Bu politika, "Ne Pişirsem" mobil uygulamasının ("Uygulama") kullanıcılarından topladığı verileri, bunların nasıl kullanıldığını ve kullanıcıların haklarını açıklar.

## 1. Veri sorumlusu

- **Hizmet sahibi:** Emre Özyörük (şahıs şirketi)
- **İletişim:** samsungsarz@outlook.com

## 2. Topladığımız veriler

### 2.1 Hesap bilgileri
- E-posta adresi (kayıt + giriş)
- Görünen ad, şehir bilgisi (kullanıcı tarafından girilen)

### 2.2 Tercih bilgileri
- Diyet kısıtlamaları, alerjiler, mutfak tercihleri
- Ramazan modu, çocuk modu durumu
- Beğenilmeyen tarif isimleri

### 2.3 Kullanım verileri
- Buzdolabı envanter listeniz (manuel ve fotoğraftan eklenen malzemeler)
- Pişirilen yemek geçmişi
- Favori tarifleriniz, alışveriş listeniz
- Yemek öneri istekleri ve geri dönüşler

### 2.4 Görsel veriler
- Buzdolabı fotoğraflarınız Supabase Storage'da saklanır
- AI tarafından malzeme tanıma için Anthropic servisine gönderilir
- **24 saat içinde otomatik olarak silinir**

### 2.5 Cihaz bilgileri
- Push bildirim tokeni (sadece bildirim göndermek için)
- Cihaz dili ve saat dilimi
- Reklam kimlikleri (sadece reklam gösterimi onayladıysanız)

### 2.6 Konum
- Bulunduğunuz il bilgisi (yemek vakitlerine uygun bildirim için)
- **Kesin GPS konumu istemiyoruz**, sadece il düzeyi

## 3. Verileri nasıl kullanıyoruz

- AI ile kişiselleştirilmiş yemek önerileri üretmek
- Buzdolabı fotoğraflarınızdan malzeme tanımak
- Saat ve şehir bazlı bildirim göndermek
- Hesabınızı yönetmek ve ödeme akışını işlemek
- Hata raporlama ve servis iyileştirmesi (anonimleştirilmiş)

**Verilerinizi reklam amaçlı üçüncü taraflara satmıyoruz.**

## 4. Üçüncü taraf hizmetler

| Hizmet | Amaç | Bölge |
|---|---|---|
| Supabase | Veritabanı, kimlik doğrulama, dosya saklama | AB |
| Anthropic (Claude AI) | Yemek önerisi + malzeme tanıma | ABD |
| RevenueCat | iOS + Android abonelik yönetimi | ABD |
| Google AdMob | Reklam gösterimi (free kullanıcılar) | Global |
| Apple Push / FCM | Bildirim gönderimi | Global |

## 5. Veri saklama süreleri

- Hesap aktif olduğu sürece: tüm hesap verileri saklanır
- Buzdolabı fotoğrafları: 24 saat sonra otomatik silinir
- Hesap silindiğinde: tüm veriler 30 gün içinde kalıcı olarak silinir

## 6. Haklarınız (KVKK + GDPR)

- Verilerinize erişme hakkı
- Düzeltme hakkı (uygulama içinden tüm bilgileri düzenleyebilirsiniz)
- **Silme hakkı** — Profil → Hesabımı sil
- Veri taşıma hakkı (talep üzerine JSON dışa aktarım)
- İtiraz ve şikâyet hakkı

Talepleriniz için: samsungsarz@outlook.com

## 7. Çocukların verisi

Uygulamamız 13 yaşın altındaki çocuklara yönelik değildir. Bilerek 13 yaş altı kişilerden veri toplamayız.

## 8. Güvenlik

- Tüm bağlantılar TLS 1.3 ile şifrelenir
- Veritabanı seviyesinde RLS (Row Level Security) — her kullanıcı yalnızca kendi verisine erişebilir
- API anahtarları sunucu tarafında saklanır, mobil uygulamada bulunmaz

## 9. Politika değişiklikleri

Bu politika güncellendiğinde uygulama içinde bildirim göstereceğiz. Önemli değişikliklerde e-posta ile de bilgilendireceğiz.

---

# Privacy Policy — Ne Pişirsem (English)

**Last updated:** April 30, 2026

This policy explains what data the "Ne Pişirsem" mobile application ("App") collects, how it is used, and your rights.

## 1. Data Controller
- **Service Owner:** Emre Özyörük (sole proprietor)
- **Contact:** samsungsarz@outlook.com

## 2. Data We Collect
- **Account:** email, display name, city
- **Preferences:** dietary restrictions, allergies, cuisine preferences, modes
- **Usage:** inventory items, cooked meal history, favorites, shopping list, suggestion requests
- **Photos:** fridge photos stored in Supabase Storage, sent to Anthropic for ingredient recognition, **automatically deleted within 24 hours**
- **Device:** push token, language, time zone, advertising ID (with consent)
- **Location:** city only — no precise GPS

## 3. How We Use Data
- Generate personalized meal suggestions via AI
- Recognize ingredients from fridge photos
- Send context-aware notifications
- Manage account and subscription
- Anonymous error reporting

We **do not sell** your data to third parties.

## 4. Third-Party Services
Supabase (EU), Anthropic Claude (US), RevenueCat (US), Google AdMob, Apple Push / FCM.

## 5. Retention
- Account data: while account is active
- Fridge photos: 24 hours
- After deletion: 30 days hard delete

## 6. Your Rights (GDPR)
Access, rectification, **deletion** (in-app: Profile → Delete Account), portability, objection.
Contact: samsungsarz@outlook.com

## 7. Children
Not directed to children under 13.

## 8. Security
TLS 1.3, database-level RLS, server-side API keys.

## 9. Changes
We will notify in-app for significant changes.
