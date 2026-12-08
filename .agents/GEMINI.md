# SpsWebBI Projesi Kuralları ve Kalıcı Hafıza

Bu dosya, `c:\Projeler\SpsWebBI` projesinde alınan tüm mimari, siber güvenlik ve iş kurallarını yeni oturumlarda eksiksiz hatırlamak için oluşturulmuştur.

## 1. Çalışma Prensibi ve Token Tasarrufu (Zorunlu)
- **Tek Turda Doğrudan Uygulama:** Kullanıcının isteği net ise onay turu beklemeden doğrudan uygulanır ve yapılan işlem kısaca Türkçe raporlanır. Yalnızca belirsiz durumlarda veya kritik/mimari değişikliklerde önce kullanıcıya sorularak onay alınır.
- **İngilizce Prompt -> Türkçe Yanıt:** Kullanıcı token tasarrufu amacıyla isteklerini (promptlarını) **İngilizce** yazsa dahi, tüm açıklamalar, sorular, kod içi kullanıcı mesajları ve raporlamalar **Türkçe** olarak yapılır.
- **Toplu Dokümantasyon:** `PROJE_DURUMU.md` dosyası her küçük adımda değil, yalnızca kullanıcı istediğinde veya Git/GitHub güncellemesi öncesinde topluca güncellenir.

## 2. Mimari ve Veritabanı Özeti
- **Proje Dizini:** `c:\Projeler\SpsWebBI` (.NET 8.0 Web Host App, Dapper, MySqlConnector, yerel Apache ECharts 5).
- **MariaDB Bağlantısı:** `127.0.0.1`, Port: `3323`, Veritabanı: `spsteks`, Kullanıcı: `root` (Şifre `appsettings.json` içinde Windows DPAPI `ENC:...` ile şifrelidir; `/db-settings` ekranından değiştirilebilir).
- **Sıfır C# DTO Kuralı (Madde 2.5):** Yeni raporlar için C# sınıfı yazılmaz; `Services/DynamicQueryService.cs` SQL sorgularından kolon ve veri tiplerini dinamik çıkarır.
- **Şifreli Token Güvenliği (`Security=0`):** Düz metin `?User=A&Security=0` ile şifresiz giriş reddedilir. Şifresiz giriş yalnızca `Security/UserTokenProtector.cs` ile üretilen AES-256 + HMAC-SHA256 imzalı token (`UT1_...`) ve `allow_passwordless = 1` yetkisi ile çalışır; giriş anında adres çubuğu `history.replaceState` ile temizlenir ve gerçek `user_id` Cookie oturumuna yazılır.

## 3. Varsayılan Hesaplar ve Hazır Raporlar
- **`admin`:** Şifre `Admin123!` (Sistem Yöneticisi)
- **`A`:** Şifre/PIN `1234` (`allow_passwordless = 1`, Token: `UT1_Pk9kKv_b7FwpHEwEjPV1s6QRKxsC7mXooD0n8k2TD8Y6fCQnaFxX1J2RAKM`)
- **Hazır Dashboard'lar:** `DASH_SIPARIS` (`DS_SIPARIS` - Satış & Sipariş) ve `DASH_STOK` (`DS_STOK` - Depo & Stok Durum).

## 4. Tasarım Stüdyosu (`designer.html`) ve İzleme Ekranı (`app.html`) Grafik/Format Hafızası
- **Formatlama ve Hizalama:** `columnFormats` (sayı/tarih maskeleri) ve `columnAlignments` / `w.align` (Excel tarzı Sola/Ortaya/Sağa SVG hizalama) tüm grafik, KPI, tablo (`<tbody>`/`<tfoot>`) ve pivot hücrelerinde ortaktır.
- **Grafik Aileleri ve 39 Alt Varyant (`CHART_SUBTYPE_CATALOG`):** 18 ana bileşen tipi (`bar`, `stackedBar`, `horizontalBar`, `line`, `area`, `pie`, `donut`, `gauge`, `treemap`, `sunburst`, `sankey`, `funnel`, `radar`, `scatter`, `heatmap`, `kpi`, `pivot`, `table`) ve `w.subType` üzerinde çalışan 39 alt ECharts varyantı + `getVariantSlotPolicy(w)` akıllı veri yuvası kuralları hem `designer.html` hem de `app.html` içinde senkronize çalışır.
- **Hamburger Menü, 3 Tema (`dark`, `light`, `spsteks`) ve Çoklu Veri Kaynağı / Bağlantı Mimarisi (`designer.html`, `app.html`, `db-settings.html`):** Sol üstteki `☰` hamburger menü sırasıyla **1. Veri Kaynağı Ayarları** (`/db-settings`), **2. Veri Kaynağı (SQL Sorgu Tanımlama)** (`#sqlEditorView`), **3. Dashboard Ekle / Tanımla** (`#dashboardEditorView`) ve **4. Yetkilendirme** (`/admin`) seçeneklerini içerir; üst çubuğun sağında doğrudan **Dashboard** seçimi ve 3 seçenekli (`🌙 Koyu Tema`, `☀️ Açık Tema`, `💎 SpsTeks Mavi`) tema kutusu bulunur. `/db-settings` ekranında sınırsız sayıda aktif bağlantı (`Canlı`, `Test1`, `Test2` vb.) tanımlanabilir; `#sqlEditorView` ekranında her SQL sorgusunun hangi bağlantıda (`connection_id`) çalışacağı seçilir ve `📋 Kopyasını Oluştur` ile Canlı/Test kopyası tek tıkla üretilir. Ayrıca bir dashboard üzerindeki her grafik bileşeni ister dashboard'un varsayılan sorgusunu ister kendi özel SQL sorgusunu (`w.dataSourceId`) kullanabilir; Akıllı Cross-Filter (`getFilteredRows`) tıklanan kolon yalnızca ilgili grafiğin veri şemasında mevcutsa filtre uygular.
- **Veri Kaynakları Grid/Modal ve Viewer Dikey Panel / Alt Durum Çubuğu (Status Bar):**
  - `#sqlEditorView` içinde veri kaynakları tam boy, sıralanabilir/aranabilir grid (`#dsMasterGridTable`) üzerinde yönetilir; `✏️ Güncelle` veya çift tık ortalanmış modal (`#dsFormSection`) açar. Kaynaklar aktif/pasif (`is_active`) yapılabilir.
  - Viewer (`app.html`): Üst başlık 36px kompakttır. Sol panel (`#controlBarSection`) dikey, parametreleri alt alta barındıran, `«` ile gizlenebilen ve `#sidebarResizer` ile fareyle 180px–520px genişletilebilen yapıdadır.
  - Viewer Alt Durum Çubuğu (`#viewerStatusBar`): Ekranın en altına sabitlenmiş 26px çubuk; aktif cross-filter rozetlerini (`Kolon = Değer ✕`), anlık kayıt sayacını (`filtrelenen / toplam`) ve `Tümünü Temizle` butonunu barındırır.
- **BI Sistem Veritabanı ve İşletme Veri Kaynakları Ayrımı (`/bi-settings` vs `/db-settings`):**
  - BI sisteminin kendi tabloları (`bi_users`, `bi_dashboards`, `bi_datasources` vb.) `appsettings.bi.json` ve `/bi-settings` ekranından yönetilir. İşletme ERP/SQL veritabanı bağlantıları ise `/db-settings` ekranından yönetilir ve ikisi birbirinden izoledir.
- **Görsel Alt Stil Galerisi (`🎨 Galeri`), Apache ECharts Görsel Araçları, 39 SVG Vektör ve Son Kullanıcı Yetki/Sağ Tuş Kuralı:**
  - `designer.html` ekranında grafik kartlarının başlığında ve sağ panelde `🎨 Galeri` ile 39 alt varyant ve 9 adet Apache ECharts görsel özelliği (`123 Değerler`, `⎯ Ortalama`, `📍 Min/Maks`, `📈 Medyan`, `🔍 Zoom Kaydırıcı`, `🧮 Veri Tablosu`, `〰️ Yumuşak Çizgi`, `🧱 Kılavuz Çizgileri`, `🏷️ Gösterge`) yer alır.
  - **Son Kullanıcı Ekranı (`app.html`) Kesin Kuralı:** Normal izleme modunda son kullanıcı grafiklerde hiçbir tasarım, alt stil veya görsel özellik değişikliği yapamaz. Normal modda bir grafiğe sağ tıklandığında açılan menüde yalnızca **Veriyi Canlı Yenile**, **Grafik Görselini İndir (PNG)** ve **Veriyi Excel (CSV) İndir** (ve aktifse *Üst Kırılıma Dön* / *Aktif Filtreleri Temizle*) seçenekleri yer alır.
  - Kullanıcının ilgili dashboard için **Tasarımı Özelleştir** (`can_edit_layout = 1`) yetkisi varsa, yalnızca sol üst hamburger menüden **`🎨 Tasarımımı Özelleştir`** seçeneğini seçerek kişisel tasarım moduna (`isUserEditMode = true`) geçtikten sonra grafiklerde değişiklik yapabilir (sağ tuş menüsünde açılan **`🎨 Grafik Alt Stili & Görsel Özellikler`**, **`✏️ Kişisel Görünümü Düzenle`** ve **`🗑️ Görünümden Kaldır`** seçenekleri yalnızca bu mod aktifken görünür ve çalışır).
  - Seçilen alt varyant ve görsel özellikler hem bileşen yapısına (`currentLayout`) hem de `localStorage` (`sps_widget_subtype_${dashId}_${widgetId}` ve `sps_widget_visual_${dashId}_${widgetId}`) içine kaydedilir.

## 5. Referans Dosyalar
- Detaylı adım özeti: `c:\Projeler\SpsWebBI\PROJE_DURUMU.md`
- Tam sohbet geçmişi: `c:\Projeler\SpsWebBI\Sohbet_Gecmisi_2026-11-05.txt` ve `c:\Projeler\SpsWebBI\Sohbet_Gecmisi_2026-11-05.pdf`

## 6. EnglishWords Projesi (`c:\Projeler\SebnemCalisma\EnglishWords`) Kuralları ve Mimarisi
- **Klasör Yapısı ve GitHub:**
  - `c:\Projeler\SebnemCalisma\EnglishWords\mobil`: .NET 9.0 MAUI Android (`net9.0-android`) mobil uygulaması.
  - `c:\Projeler\SebnemCalisma\EnglishWords\www`: Vercel üzerinde çalışan statik Web uygulaması (`vercel.json` içinde `"outputDirectory": "."`, `package.json` olmadan doğrudan statik deploy).
  - GitHub Reposu: `https://github.com/KCanakli/EnglishWords.git` (`main` branch).
- **Mobil APK Derleme Kuralı:**
  - Paket kimliği (`<ApplicationId>`) `com.englishwords` olarak sabitlenmiştir (`sebnem` ibaresi kullanılmaz).
  - Derleme çıktısı: `c:\Projeler\SebnemCalisma\EnglishWords\mobil\bin\Debug\net9.0-android\com.englishwords-Signed.apk`.
  - Derleme yapılırken `mobil\global.json` (`9.0.321` SDK) kullanılması için mutlaka `Set-Location "c:\Projeler\SebnemCalisma\EnglishWords\mobil"; dotnet build -c Debug` komutu çalıştırılır.
- **Supabase Bağlantısı (Mobil & Web Ortak Veritabanı):**
  - `SupabaseUrl`: `https://ofhvpucudqdfhawijggl.supabase.co`
  - `SupabaseAnonKey`: `sb_publishable_1xLl1t1ZGfLzQSd-ukU3qA_YNhPaCHD`
  - Tablolar: `public.users` ve `public.answer_logs` (`mobil/supabase_schema.sql`). Hem mobil APK hem de Vercel web sürümü aynı tabloları ve ortak Liderlik Tablosunu (`Leaderboard`) kullanır.
- **Oyun Modları, Süre Limitleri ve 5-Level Şampiyonluk Kuralları (Mobil ve Web Senkron):**
  - **40 Kart:** `ing sebo.pdf` dosyasından `mobil/extract_cards.py` ile yalnız resimleri kırpılmış 40 aktivite kartı (`card_01.png`..`card_40.png`) ve `cards.json`.
  - **Mod 1 (Çoktan Seçmeli):** Soru başına **30 saniye** geri sayım süresi (`⏱️ 30 sn`), İngilizce sesli okuma (`TextToSpeech` / Web Speech API), 4 Türkçe şık, doğru cevap **+10 puan**.
  - **Mod 2 (Harf Tahmin / Hangman):** Soru başına **90 saniye** geri sayım süresi (`⏱️ 90 sn`), **6 Kalp (`❤️`)**, A-Z klavye, ekranı/klavyeyi kilitlemeyen **4 saniyelik sınırsız İpucu bandı** ve `Math.Max(1, 10 - hintCount)` dinamik puanlama.
  - **5-Level İlerleme Mimarisi:** 40 soru 10'ar adetlik 4 havuza bölünür (L1: 1..10, L2: 11..20, L3: 21..30, L4: 31..40). Level 1'deki 10 sorunun tamamı doğru cevaplanana kadar Level 2'ye geçilmez. Level 2 (20 soru: `2xL2 + 2xL1`), Level 3 (30 soru: `2xL3 + 2xL2 + 1xL1`), Level 4 (40 soru: `2xL4 + 2xL3 + 1xL2 + 1xL1`) arka arkaya hatasız tamamlanmalıdır; her yanlışta ilgili level en baştan başlar. 5. Level (Süper Level) 40 soruyu karışık sorar.
  - **Şampiyonluk Sıralaması:** En kısa zamanda en çok doğru soru çözen (`CorrectCount DESC`, `ElapsedSeconds ASC`) öğrenci Şampiyon olur.

## 7. Lilu Projesi (`c:\Projeler\Lilu`) Kuralları ve Kalıcı Hafıza
- **Kapsam, Gizlilik & Sert Siber Güvenlik (Kritik):** Doğum sonrası **0–6 yaş anne ve çocuk gelişimini izleme** uygulaması. Kamuya duyurulmaz; GitHub reposu kesinlikle **Private** (`https://github.com/KCanakli/Lilu.git`, `main` branch, yazar e-postası `kamuran.canakli@gmail.com`). Web/Vercel sürümü tamamen kaldırıldı; proje yalnızca **Android & Apple iOS** native mobil uygulamasıdır. Sert siber güvenlik kuralları geçerlidir: `expo-secure-store` (iOS Keychain / Android Keystore), tuzlanmış çok turlu SHA-256 6 haneli güçlü PIN (`123456`/`000000` reddedilir), 3 hatalı denemede artan brute-force kilidi, 60 sn arka plan otomatik kilitleme, FaceID/Parmak İzi (`expo-local-authentication`), HTTPS zorunluluğu, parametreli SQL, sıfır hassas log ve Supabase RLS (`auth.uid() = user_id`).
- **Çoklu Tema & Çoklu Dil (Zorunlu):** `AppPreferencesContext` (`useAppPrefs`) üzerinden 4 dinamik tema (`peach`, `lavender`, `mint`, `night` gece emzirme koyu modu) ve çoklu dil (`tr`, `en`, `de` — `t()` sözlüğü) desteklenir. **Login ekranında (`LoginScreen.tsx`) kullanıcı giriş yapmadan önce istediği dile ve temaya anında geçebilir.**
- **Teknoloji & Online/Offline Mimari:** **React Native 0.88 + Expo SDK 58 + TypeScript** (`platforms: ["ios", "android"]`) + gerçek Native SQLite (`expo-sqlite` offline-first + `sync_queue` outbox) + `Supabase` (`supabase_schema.sql` sıkı `auth.uid() = user_id` RLS kurallı) + `eas.json` (Mac olmadan bulutta Android `.apk` ve iOS TestFlight `.ipa` üretimi). Kullanıcı React öğrenmek istediği için yeni özelliklerde C# karşılaştırmalı kısa notlar paylaşılır.
- **UX & Görsel Kuralı:** Menü ve seçeneklerde yazıdan çok özel pastel `react-native-svg` illüstrasyonlar (`src/components/Illustrations.tsx`, `src/components/VisualTile.tsx`) ön plandadır; yazılar yalnızca açılıp kapatılabilen **hint (ipucu)** olarak gösterilir. Ana ikon: `LiluLogo.jpeg` → `assets/icon.png`.
- **Mevcut Modüller:** Çoklu Çocuk Profili (`ChildModal.tsx` — klavyesiz Yıl/Ay/Gün ızgara tarih seçici, yalnız Kız/Erkek, kan grubu çipleri, sabit footer Kaydet), Günlük Rutinler (son açılan rutini hatırlar; sağ üstte `☰` rutin menüsü, açık rutin menüde gizli) + Yörüngeli Beslenme Kronometresi (`OrbitFeedingClock.tsx` + global `FeedingTimerContext` — ekran değişince durmaz, alt ortada `↺` sıfırlama, uygulama içi numpad ile dakika, `[Dakika | Kaydet]` tek satır), Büyüme & WHO 0–72 Ay Persentil, T.C. 0–6 Yaş Aşı Takvimi, Gelişim Basamakları, Anne Günlüğü, Ayarlar. Kilit ekranında kalınan ekran (`📍 Beslenme • Sol Göğüs • ⏱`) ve sürüm satırı gösterilir; native splash'ta Lilu logosu görünür.
- **APK Derleme & Sürüm (Token Harcamadan):** `c:\Projeler\Lilu\build-apk.bat` (sürümü otomatik artırır → `dist\Lilu-v<sürüm>-b<build>.apk`; `--no-bump` artırmaz). Tek sürüm kaynağı `version.json` + `scripts/bump-version.mjs`; canlıya çıkışta `reset-version-prod.bat` → `v1.0.0 Build 1 (prod)`. `android/` git'e girmez; native özelleştirmeler `native-overrides/` + `scripts/patch-android.mjs` (splash logosu + Windows yol sınırı için `CMAKE_OBJECT_PATH_MAX=200`, `buildStagingDirectory C:/b`). Ortam: JDK 21 (`C:\Program Files\Android\openjdk\jdk-21.0.8`), Android SDK `%LOCALAPPDATA%\Android\Sdk`, NDK 27.1. Detaylar: `c:\Projeler\Lilu\.agents\GEMINI.md`.
