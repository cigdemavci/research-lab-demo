# Ajan kayıtları
Yalnızca ekleme yapılır; eski kayıt değiştirilmez.

## LOG-0001
- **Tarih:** 23.12.2026
- **İstek:** Modern arayüz tasarımı literatürüne bakıp demo sayfasını buna göre güncellemek
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/arayuz-iyilestirme`, PR yok
- **Base:** `9b98a46`; head bu kaydı içeren commit
- **Yapılan:** `index.html` düzeni, yazı boyutları, düğmeler, dil ve açılır bölümler; `docs/tasarim-ilkeleri.md`. Simülasyon kuralları değişmedi.
- **Doğrulama:** 4 demo × 2 tema × 3 genişlik (1280, 768, 390 px) Chromium'da açıldı: betik hatası ve yatay taşma yok, 44 px'ten kısa düğme yok, ölçülen metinlerde kontrast 4,5:1 ve üstü (logo ve çizim içi yazılar elle bakıldı)
- **Yapılmayan:** Kullanıcı testi, ekran okuyucu testi, Safari ve Firefox denemesi, kaynakların tam metin okuması
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0002
- **Tarih:** 23.12.2026
- **İstek:** "Siteyi yayınla" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; herkese açık sayfa değişir, insan onayı alındı
- **Dal / PR:** `claude/arayuz-iyilestirme` → `main`, PR yok
- **Base:** `9b98a46`; çalışma sürerken `main` `f87cbd6` oldu (başka oturum, yeni siber güvenlik senaryosu); head bu kaydı içeren birleştirme commit'i
- **Yapılan:** `f87cbd6` temel alındı, LOG-0001 değişiklikleri üstüne yeniden uygulandı
- **Doğrulama:** Siber güvenlik senaryosunun 98 durumu `f87cbd6` ile aynı; 4 demo × 2 tema × 3 genişlik yeniden denendi
- **Yapılmayan:** Kullanıcı testi, Safari ve Firefox denemesi
- **Bekleyen insan kararı:** Yok
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** `git revert -m 2 <birleştirme commit'i>` sayfayı `f87cbd6` hâline döndürür
