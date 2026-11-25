# Siret: backend (ödeme ve QR hariç) ve yük testleri

**Sahiplik:** `backend/` (ödeme ve QR modülleri hariç), `load-tests/`.
**Teknoloji (değişmez):** Node.js + Express, PostgreSQL + Prisma, JWT (access + refresh rotation), FCM gönderimi.

**Kontrat kuralları** (mobil bunlara göre yazıldı):
- Para her zaman tam sayı **kuruş** olarak tutulur.
- Tarihler ISO formatında ve UTC olarak gönderilir.
- Hata gövdesi `{ code, message }` biçimindedir; ortak dokümandaki hata kodları birebir kullanılır.
- Listeler cursor ile sayfalanır: `{ items, nextCursor }`.
- `POST /orders` isteği `Idempotency-Key` başlığı olmadan kabul edilmez.

## Mobilin hazır olarak beklediği endpoint'ler
- **Kimlik:**
  - `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/verify-email`
  - `POST /users/me/device-token`
  - `DELETE /users/me`: hesap silinmiş olarak işaretlenir (soft delete), kişisel veriler anonimleştirilir.
- **Profil:** `GET /users/me` → `{ user, impact { packagesSaved, kgSaved, moneySaved } }`
- **Paket:**
  - `GET /packages/nearby?lat&lng&radius&cursor&category&maxPrice`
  - `GET /packages/{id}`
- **Sipariş:**
  - `POST /orders`
  - `GET /orders/me?cursor`
  - `GET /orders/{id}`

## Yeni karar sonrası değişecekler (kontrat onayından sonra)
Ayrıntılar `04_REPO_DEGISIKLIKLERI.md` dosyasında, bölüm 1 ve 5:
- Rol adı `CUSTOMER` olacak.
- `emailVerified` alanı eklenecek.
- `Neighborhood` tablosu ve `GET /neighborhoods` endpoint'i gelecek.
- `nearby` sorgusu `neighborhoodId` ile de çalışacak.
- Pakete `category`, `contentHints` ve `allergens` alanları eklenecek.

## 2 haftalık plan
| Gün | İş | Staj defteri için |
|---|---|---|
| 1 | Ürün kararı toplantısı. Backend iskeleti: Express, Prisma, `.env.example`, health endpoint'i. | Katmanlı backend yapısı, ortam değişkenleri |
| 2 | Prisma şeması (User, Business, Package, Order, Neighborhood) ve migration. | Veri modelleme, ilişkiler, indeksler |
| 3 | Kimlik doğrulama: register, login, JWT, refresh rotation. | Token güvenliği, refresh token rotasyonu |
| 4 | E-posta doğrulama, hata formatı middleware'i, rate limit. | Merkezi hata yönetimi |
| 5 | `GET /neighborhoods` ve mahalle seed verisi. | Referans veri yönetimi |
| 6 | `GET /packages/nearby` (PostGIS ya da Haversine, cursor ile sayfalama). | Konum sorguları, sayfalama |
| 7 | `GET /packages/{id}`. `POST /orders`: Idempotency-Key, stok düşme, transaction. | Eşzamanlılık, çift siparişi önleme |
| 8 | `GET /orders/me`, `GET /orders/{id}`, süresi dolan rezervasyonları kapatan zamanlanmış iş. | Zamanlanmış işler, durum makinesi |
| 9 | `GET /users/me` ve impact hesabı, `DELETE /users/me`, FCM token kaydı. | KVKK, anonimleştirme |
| 10 | k6 ile yük testi (`nearby` ve `POST /orders`) ve rapor. | Yük testi, darboğaz analizi |

## Yeni sekmede başlatma metni
```
SonLokma backend geliştiricisi Siret'im. Repo: alitopraktug/sonlokma. Klasörlerim: backend/ (ödeme ve QR hariç), load-tests/.
devir/00_DURUM.md, devir/02_SIRET_backend.md, devir/04_REPO_DEGISIKLIKLERI.md ve api-contract/openapi.draft.yaml dosyalarını oku.
Bugün plandaki <N>. gündeyiz. Kontrattaki adlar, alanlar ve durumlar birebir kullanılsın; sırlar .env'de. Küçük commit'ler ve test.
Kontrat dışına çıkarsan "bu bir kontrat değişikliği, ekiple konuşulmalı" diye işaretle.
Gün sonunda o güne ait staj defteri metnini yaz.
```
