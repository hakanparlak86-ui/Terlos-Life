# Terloş Life 1.0 — PWA

## iPhone kurulumu (GitHub Pages)
1. ZIP'i aç. GitHub'da `terlos-life` adlı yeni depo oluştur; eski Checklist deposunu değiştirme.
2. ZIP içindeki uygulama dosyalarını (index.html, style.css, app.js, manifest.webmanifest, sw.js, üç PNG ikon) deponun köküne yükle.
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. GitHub Pages'in verdiği HTTPS adresini Safari'de aç. Paylaş → Ana Ekrana Ekle.
5. Güncellemelerden önce Ayarlar → JSON yedek indir. Aynı site adresi ve veri şeması korunmalı; yeni sürümlerde servis çalışanının CACHE sürümü artırılmalı.

Yerel test için bu klasörde `python3 -m http.server 8000` çalıştır, tarayıcıda `http://localhost:8000` aç. Kurulum ve çevrimdışı PWA için HTTPS veya localhost gerekir.

## İlk sürüm
15 takip modülü: fitness (30 başlangıç hareketi, özel hareketler, programlar, set/tekrar/kg, RPE, ısınma/drop/failure, superset etiketi, dinlenme, önceki değerler, geçmiş, 1RM, kas set hedefleri, sağ-sol setler, plaka hesabı, Hevy CSV aktarım önizlemesi), cilt, beslenme, su, ürün dolabı, sigara, uyku, sağlık, akademi, finans, seyahat, araç, rutinler, alışkanlıklar, vücut gelişimi. Nöbet takvimi elle veya CSV/metin tarih listesiyle girilir; nöbet/nöbet ertesi günleri atlayan aylık fitness planı onayla kaydedilir. Yerel Türkçe hızlı komutlar (su, sigara, saatli rutin), sesle yazma (tarayıcı desteği varsa) ve fotoğraf önizlemesi; JSON yedek/geri yükleme.

## Henüz tamamlanmayanlar
Gerçek OpenAI bağlantısı ve hafızası, fotoğraf analizi, PDF/Excel/OCR nöbet tablosundan isim seçimi, otomatik bilimsel kaynak takibi, lisanslı video/anatomik görsel kütüphanesi, tam Hevy eşdeğerliği, sosyal özellikler, gelişmiş AI koç, bulut eşitleme, Apple Health/Watch, kilit ekranı ve arka plan bildirimleri. Hatırlatıcılar yalnız açık uygulamada çalışır. Superset grup etiketi; otomatik superset sayacı yoktur. Hevy CSV yalnız desteklenen ağırlık/tekrar başlıklarıyla çalışır; gerçek dışa aktarım dosyasıyla doğrulanmalıdır. İlk işlev testleri Chromium'da enjekte edilen sayfa ve taklit yerel depolamayla yapılmıştır; gerçek iPhone/Safari, HTTPS, servis çalışanı ve kalıcı depolama henüz test edilmemiştir.

## Veri ve güvenlik
Kayıtlar cihazın tarayıcı localStorage alanındadır. Şifreli tıbbi kasa değildir; hasta kimliği ve klinik hasta verisi girme. Fotoğraf depolama kotası sınırlıdır. Tarayıcı verisi silinirse veya adres değişirse kayıtlar kaybolabilir; yedek al. Yedekler özel bilgi içerir, GitHub'a yükleme. Depoya yalnız uygulama kodu ve ikonları yükle. API anahtarını hiçbir zaman tarayıcı koduna veya GitHub'a koyma. Gerçek AI entegrasyonunda kimlik doğrulamalı sunucu, sunucu tarafında API anahtarı ve açık veri paylaşım izni gerekir. Sesle yazma tarayıcı sağlayıcısına ses gönderebilir. Yerel komutlar dil modeli değildir. Sağlık ve fitness hedefleri ayarlanabilir örnek değerlerdir, klinik tavsiye değildir.
