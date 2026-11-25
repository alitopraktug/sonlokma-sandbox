# Aktif repoda değişmesi gerekenler (yeni ürün kararına göre)

İşaretler: 🟥 = **kontrat değişikliği, ekiple konuşulmalı**; 🟨 = ekip onayı (klasör veya doküman); 🟩 = kişinin kendi alanı.

## 1. Kontrat: `api-contract/openapi.draft.yaml` (PR #2) 🟥
- [ ] `UserRole`: `STUDENT | BUSINESS | ADMIN` → `CUSTOMER | BUSINESS | ADMIN`
- [ ] `User.isStudentVerified` kaldır; yerine `emailVerified: boolean`
- [ ] `POST /auth/register`: `.edu.tr` kuralı ve öğrenci doğrulaması kalkar; doğrulama herkes için mi olacak (karar 2)?
- [ ] `GET /packages/nearby`: `lat`/`lng` yanında `neighborhoodId` kabul etsin (ikisinden biri zorunlu)
- [ ] Yeni endpoint: `GET /neighborhoods?q=&city=` → `{ id, name, district, city, center: {lat,lng} }[]`
- [ ] `Package` şemasına ekle: `category` (`BAKERY | CAFE | RESTAURANT | MARKET`), `contentHints: string[]`, `allergens: Allergen[]`, `photoIsRepresentative: boolean`
- [ ] `Allergen` enum'u: 14 yasal alerjen listesi (karar 4)
- [ ] `Order` içine paket özeti: `package { title, businessName, pickupStart, pickupEnd }` (mobil bunu zaten varsayıyor)
- [ ] Mobil kodda `⚠️ KONTRAT` notu düşülen alanlar netleşsin:
  - nearby öğe alanları
  - paket detayı + işletme bilgisi
  - `Impact.kgSaved` tipi ve `moneySaved`'in kuruş olması
  - `PAYMENT_CALLBACK_PATH`

## 2. Ortak dokümanlar 🟨
- [ ] `README.md`: kampüs ve öğrenci ifadeleri; yeni proje tanımı (taslaktaki README metni)
- [ ] `00_ORTAK_Proje_ve_Entegrasyon.md`: hedef kitle, rol adı, mahalle akışı, yeni alanlar
- [ ] `CONTRIBUTING.md` (PR #1): sahiplik tablosuna Siret ve Yusuf'un güncel alanları
- [ ] KVKK aydınlatma metni: konum yerine mahalle seçimi, genel kullanıcı ifadesi (hukuki onay gerekli)

## 3. Klasör adı 🟨
- [ ] `mobile/lib/features/student/` → `mobile/lib/features/customer/` ve aynı değişiklik `mobile/test/` altında
  - Ekip onayı gerekiyor. Onaydan sonra tek bir commit'te `git mv` ile yapılmalı; aynı commit'te başka değişiklik olmamalı.
  - Etkilenen import'lar: `app_router.dart` ve tüm testler

## 4. Mobil (Toprak) 🟩
| Dosya | Değişiklik |
|---|---|
| `core/auth/auth_repository.dart` | `UserRole.STUDENT` → `CUSTOMER`, `isStudentVerified` → `emailVerified` |
| `core/router/app_router.dart` | yönlendirme `CUSTOMER` ile; yeni rota `/neighborhood` |
| `core/config/env.dart` | `CAMPUS_LAT/LNG` → `DEFAULT_LAT/LNG` (şehir merkezi) |
| `core/theme/app_theme.dart` | yeni renk ve yazı tokenları (krem, zeytin, kiremit, kraft, fiş; Bricolage Grotesque, Inter, IBM Plex Mono) |
| `auth/presentation/register_screen.dart` | `.edu.tr` ipucu ve doğrulama yönlendirmesi kalkar; KVKK metni güncellenir |
| `auth/presentation/validators.dart` | `isStudentEmail` kaldırılır |
| `discover/.../location_provider.dart` | kampüs yedeği yerine "mahalle seç" durumu |
| `discover/` | yeni `neighborhood_picker_screen.dart` ve `neighborhood_repository` |
| `discover/.../package_map_view.dart` | "Kampüse dön" → "Konumuma dön" |
| `discover/.../package_card.dart` | yeni kart düzeni, "Son N paket" damgası, "Temsilî görsel" etiketi |
| `package_detail/` | kategori, `contentHints`, alerjen satırları; "Paketi ayırt" metni |
| `orders/presentation/qr_screen.dart` | fiş görünümlü teslim alanı, kısa kod, "Yol tarifi al" |
| `profile/presentation/profile_screen.dart` | "Öğrenci" rozeti kalkar |
| testler | rol adı, kayıt, mahalle, kart ve detay testleri |

## 5. Backend (Siret) 🟩 (kontrat onayından sonra)
- Prisma: `Role` enum, `User.emailVerified`, `Neighborhood` tablosu, `Package.category/contentHints/allergens`
- `nearby` sorgusu `neighborhoodId` ile çalışmalı (mahalle merkezi + yarıçap)
- Mahalle seed verisi (karar 1'e göre)

## 6. İşletme, ödeme, QR, CI (Yusuf) 🟩
- Paket Oluştur ekranı: kategori, içerik ipuçları, alerjen, önizleme
- QR doğrulamada hata nedenleri (geçersiz, süresi dolmuş, kullanılmış)
- CI: PR #4'ü sahiplenip `main` hedefli hale getirmek; backend workflow'u
