# SonLokma – Aktif Durum (25 Kasım 2026)

## Ürün kararı (yeni)
- Uygulama **herkes** için. Kampüs sınırı, öğrenci şartı ve `.edu.tr` varsayımı kalkıyor.
- Ekranlarda "öğrenci" yerine "kullanıcı" ya da "müşteri" yazılacak.
- Konum izni yoksa **mahalle seçerek** keşif yapılabilecek.
- Tasarım fikri "mahallenin gün sonu tezgâhı": krem zemin, zeytin yazı, kiremit düğme, kraft kese, fırın fişi ve esnaf damgası.
- Ürün ve tasarım taslağı: https://claude.ai/artifact/GoJHro6ZXRvRvgohTns1dE (özel link; ekiple Share menüsünden paylaşılmalı).

## Ekip ve sahiplik
| Kişi | Sorumluluk | Klasör |
|---|---|---|
| Toprak | Ortak mobil altyapı + müşteri ekranları | `mobile/lib/core/`, `mobile/lib/features/student/` (→ `customer/` önerisi), mobil testler |
| Siret | Backend (ödeme ve QR hariç), yük testleri | `backend/` (ödeme/QR modülleri hariç), `load-tests/` |
| Yusuf | İşletme ekranları, ödeme, QR, admin, CI | `mobile/lib/features/business/`, backend ödeme+QR modülleri, admin, `.github/` |

> ⚠️ GitHub'a davetli hesaplar: `siretulasli`, `RuzgarTugtek`, `berkaycalti` (stajyer sorumlusu). Yusuf'un GitHub kullanıcı adı netleşmeli; `RuzgarTugtek` Yusuf değilse Yusuf ayrıca davet edilmeli.

## Repo: https://github.com/alitopraktug/sonlokma (public)
- `main`: sadece iskelet (`d66c615 chore: initial repo skeleton`).
- Açık PR'lar (inceleme bekliyor):
  - #1 `docs/ben-contributing` → main: CONTRIBUTING + LF satır sonları
  - #2 `feature/ben-openapi-draft` → main: **[CONTRACT]** OpenAPI taslağı (öğrenci odaklı, güncellenmeli)
  - #3 `feature/ben-mobile-core` → main: mobil uygulama (core, keşif, ödeme, QR, siparişler, profil). CI'da 45 test geçti.
  - #4 `ci/ben-flutter-checks` → `feature/ben-mobile-core`: Flutter analyze+test workflow (taslak; CI Yusuf'un alanı, onay bekliyor)
- **Push edilmemiş yerel dal:** `feature/ben-ux-polish` (14 commit, #3'ün üstünde):
  - konum izni rehberi, push ile canlı yenileme, iskelet yükleme, harita kamera takibi
  - ödemeye devam et, KVKK onayı, profil/doğrulama/sayfalama testleri
  - Gizli test reposunda (`alitopraktug/sonlokma-sandbox`) **89 test geçti**.
  - ⚠️ Bu commit'lerde hâlâ "öğrenci/kampüs" varsayımları var. Yeni ürün kararıyla birlikte güncellenecek.

## Mobil: bitmiş olanlar (#3 + ux-polish)
- Giriş, kayıt, e-posta doğrulama; token yenileme (tek seferlik refresh)
- Keşfet: harita (cluster, debounce) + liste, filtreler, cursor sayfalama, konum izni durumları
- Paket detayı → sipariş (Idempotency-Key) → iyzico WebView → polling ile ödeme doğrulama → ödemeye devam et
- QR teslim ekranı (parlaklık, otomatik yenileme), siparişlerim, sipariş detayı
- Profil + sosyal etki, hesap silme (KVKK)
- FCM push yönlendirme + ön planda canlı yenileme

## Yeni karara göre bekleyen işler
Ayrıntılar `04_REPO_DEGISIKLIKLERI.md` dosyasında. Kişi bazlı planlar `01_`, `02_` ve `03_` dosyalarında.
