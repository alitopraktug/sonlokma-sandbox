# Toprak: ortak mobil altyapı ve müşteri ekranları

**Sahiplik:** `mobile/lib/core/`, `mobile/lib/features/student/` (onaylanırsa adı `customer/` olur) ve mobil testler.

**Teknoloji (değişmez):** Flutter, Riverpod 2, go_router, dio, freezed, google_maps_flutter, FCM.

**Kurallar:**
- Kontrattaki adlar birebir kullanılır.
- Gizli bilgiler koda yazılmaz, `--dart-define` ile verilir.
- Her ekranın hata durumu ve testi olur.
- Kontrat ya da klasör değişikliği önce ekip onayına sunulur.

## Başlangıç durumu
- PR #3 açık.
- Yerelde `feature/ben-ux-polish` dalında 14 commit var. Sandbox'ta 89 test geçti.
- Yeni karar sonrası yapılacaklar: `04_REPO_DEGISIKLIKLERI.md`, bölüm 4.

## 2 haftalık plan
Her gün küçük ve gerçek bir PR ya da commit.

| Gün | İş | Staj defteri için |
|---|---|---|
| 1 | Ürün kararı toplantısı. `ux-polish` dalının ilk 3 commit'i (konum rehberi, push ile yenileme, iskelet yükleme) push edilir ve PR açılır. | Hedef kitlenin genişletilmesi kararı. Konum izni reddedildiğinde kullanıcıya yol gösterme. Push ile canlı yenileme. |
| 2 | Kalan `ux-polish` commit'leri (ödemeye devam, KVKK, testler) için PR. | Yarım kalan ödemeye güvenle devam etme, idempotency, KVKK onayı. |
| 3 | Kontrat PR'ını yeni karara göre güncelleyip ekibe sunmak (rol, mahalle, alerjen). | API sözleşmesinde değişiklik süreci, geriye uyumluluk. |
| 4 | Tema: renk ve yazı token'ları (`app_theme.dart`), yazı karakterleri. | Tasarım token'ları, erişilebilir kontrast. |
| 5 | `UserRole` → `CUSTOMER`, `.edu.tr` kontrolünün kaldırılması, kayıt akışı ve testleri. | Rol modelinin sadeleştirilmesi, testlerin güncellenmesi. |
| 6 | Onay çıktıysa `student/` → `customer/` klasör taşıma (tek commit, `git mv`). | Güvenli yeniden adlandırma. |
| 7 | Mahalle seçimi ekranı ve repository (mock veriyle). | Konuma alternatif keşif, arama ve debounce. |
| 8 | Keşfet: mahalleyle `nearby` çağrısı, yeni paket kartı, "Son N paket" damgası. | Kart tasarımı, durum gösterimi. |
| 9 | Paket detayı: kategori, alerjen, "Temsilî görsel" etiketi. | Gıda güvenliği bilgisinin sunumu. |
| 10 | Teslim fişi (QR'lı fiş, kısa kod, yol tarifi) ve uçtan uca test. Demo. | Entegrasyon testi, sprint değerlendirmesi. |

## Yeni sekmede başlatma metni
```
SonLokma mobil geliştiricisi Toprak'ım. Repo: alitopraktug/sonlokma. Klasörlerim: mobile/lib/core, mobile/lib/features/student (customer önerisi), mobil testler.
devir/00_DURUM.md, devir/01_TOPRAK_mobil.md ve devir/04_REPO_DEGISIKLIKLERI.md dosyalarını oku.
Bugün plandaki <N>. gündeyiz. Yalnızca o günün işini yap, küçük ve açık commit'ler at, testleri sandbox'ta (alitopraktug/sonlokma-sandbox) doğrula.
Kontrat dışına çıkarsan "bu bir kontrat değişikliği, ekiple konuşulmalı" diye işaretle. Commit ve PR'larda AI/Claude izi olmasın.
Gün sonunda o güne ait staj defteri metnini, gerçekte yapılanlara göre yaz.
```
