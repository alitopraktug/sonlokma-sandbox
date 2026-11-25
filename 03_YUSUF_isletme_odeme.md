# Yusuf: işletme ekranları, ödeme, QR, admin ve CI

**Sahiplik:**
- `mobile/lib/features/business/`
- Backend ödeme ve QR modülleri (`backend/src/modules/payments`, `backend/src/modules/qr`)
- Admin paneli
- `.github/workflows/`

**Toprak'ın core katmanında hazır olanlar:**
- `ApiClient` ve `ApiError.userMessage`
- `AuthController`: rol `BUSINESS` ise kullanıcıyı `/business` rotasına yönlendirir.
- `PushService`
- `Fmt.kurus`
- Tema

## Mobilin ödeme ve QR için beklediği endpoint'ler
- `POST /orders/{id}/checkout` → `{ paymentPageUrl }`. Bu adres iyzico sandbox ödeme formunu açar.
- Ödeme sonucu backend'e callback ile gelir. Mobil, WebView'daki sonuca güvenmez; sonucu `GET /orders/{id}` ile sorgulayarak öğrenir (polling).
- `PAYMENT_CALLBACK_PATH` şu an varsayılan olarak `/payments/callback`. ⚠️ Bu yol kontratta yok, netleşmesi gerekiyor.
- `GET /orders/{id}/qr` → `{ token, expiresAt }`. Token kısa ömürlü; mobil, süresi dolmadan yenisini ister.
- `POST /business/orders/verify-qr`: işletme QR'ı okutunca çağrılır.
  - Sipariş `PICKED_UP` olur.
  - Müşteriye `ORDER_PICKED_UP` bildirimi gider.
- Push bildirimlerindeki `data.type` değerleri: `ORDER_PAID`, `ORDER_PICKED_UP`, `PICKUP_REMINDER`, `RESERVATION_EXPIRED`.

## 2 haftalık plan
| Gün | İş | Staj defteri için |
|---|---|---|
| 1 | Ürün kararı toplantısı; PR #4 (CI) incelemesi ve sahiplenilmesi | CI/CD kavramları |
| 2 | CI'ın `main` dalını hedeflemesi; backend workflow'u | Otomatik test hattı |
| 3 | İşletme giriş ekranı ve işletme kabuğu (`/business`) | Rol bazlı yönlendirme |
| 4 | Paket Oluştur formu: kategori, içerik ipuçları, alerjen, fiyat, saat | Form doğrulama |
| 5 | Önizle ve yayınla; işletmenin paket listesi | Kullanıcı onay adımı |
| 6 | Backend: iyzico sandbox ödeme başlatma ve callback | Ödeme entegrasyonu, imza doğrulama |
| 7 | Backend: QR token üretimi ve doğrulama (tek kullanımlık, süreli) | Güvenli token tasarımı |
| 8 | İşletmenin QR okutma ekranı ve hata nedenleri | Kamera ile tarama, hata durumları |
| 9 | Admin: işletme onayı | Yetkilendirme |
| 10 | Gün sonu özeti; ödemeden teslime uçtan uca test; demo | Entegrasyon testi |

## Yeni sekmede başlatma metni
```
SonLokma'da işletme ekranları, ödeme, QR, admin ve CI'dan sorumlu Yusuf'um. Repo: alitopraktug/sonlokma.
devir/00_DURUM.md, devir/03_YUSUF_isletme_odeme.md, devir/04_REPO_DEGISIKLIKLERI.md ve api-contract/openapi.draft.yaml dosyalarını oku.
Bugün plandaki <N>. gündeyiz. Toprak'ın mobile/lib/core katmanını kullan ama değiştirme (gerekirse ona öner). Kontrat adları birebir; sırlar env'de.
Kontrat dışına çıkarsan "bu bir kontrat değişikliği, ekiple konuşulmalı" diye işaretle.
Gün sonunda o güne ait staj defteri metnini yaz.
```
