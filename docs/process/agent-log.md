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

## LOG-0003
- **Tarih:** 23.12.2026
- **İstek:** "siteye uluslararası dil desteği ekle" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `f87cbd6`; çalışma sürerken `main` `47f7606` oldu, onunla birleştirildi; head bu kaydı içeren birleştirme commit'i
- **Yapılan:** İngilizce çeviri, dil seçici, `?lang=` bağlantısı ve tarayıcı diline göre ilk seçim; dar ekranda başlık ve ClinAssure kanıt listesi düzeni. Simülasyon kuralları değişmedi.
- **Doğrulama:** Chromium'da 1280 ve 375 px'te İngilizce sürümün dört demosu ve senaryoları tarandı: Türkçe kalan metin ve betik hatası yok. Türkçe davranış testleri geçti; 375–1280 px'te taşma yok.
- **Yapılmayan:** Çevirinin insan tarafından gözden geçirilmesi, ekran okuyucu testi, Safari ve Firefox denemesi
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** `git revert -m 2 <birleştirme commit'i>` sayfayı `47f7606` hâline döndürür

## LOG-0004
- **Tarih:** 23.12.2026
- **İstek:** "Software & Systems Lab diyelim o zaman" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `d6819cc` (LOG-0003, sahibin onayıyla yayınlandı); head bu kaydı içeren commit
- **Yapılan:** Sayfa başlığı, üst bölüm, simge ve README'de laboratuvar adı "Software & Systems Lab" oldu; Dr. Çiğdem Avcı adı alt satıra alındı. Demolar değişmedi.
- **Doğrulama:** İki dil, iki tema, 1280 ve 375 px'te ekran görüntüsüne bakıldı; demo ve dil testleri geçti, 375–1280 px'te taşma yok
- **Yapılmayan:** Adın başka laboratuvarlarca kullanılıp kullanılmadığına ve bölüm onayı gerekip gerekmediğine bakılmadı
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0005
- **Tarih:** 23.12.2026
- **İstek:** Demoların temsili olduğunu, ürün olmadığını ve araştırma kısmının "company confidential" olduğunu söyleyen uyarı (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; metin depo sahibinin isteğine göre
- **Dal / PR:** `claude/arayuz-iyilestirme` → `main`, PR yok
- **Base:** `5f719e9`; head bu kaydı içeren commit
- **Yapılan:** Her demonun üstünde görünen Türkçe ve İngilizce uyarı, README'ye aynı metin
- **Doğrulama:** İki dil, iki tema, 1280 ve 390 px; betik hatası ve taşma yok
- **Yapılmayan:** Hukuki inceleme
- **Bekleyen insan kararı:** Yok
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0006
- **Tarih:** 23.12.2026
- **İstek:** Üniversite, bölüm ve yürütücüyü kısaca anlatan, organizasyon şemasını lab ekibi olarak gösteren "Hakkımızda" sayfası (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; kişi adları herkese açık sayfaya girer, yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `fb3fea8`; head bu kaydı içeren commit
- **Yapılan:** Beşinci sekme (`?tab=about`), Türkçe ve İngilizce. Demo uyarısı bu sekmede gizlenir, demolarda görünür.
- **Kaynaklar:** Ekip: `ise-lab-handbook`, `docs/ise-lab-organization.md` (`75c52de`, durumu "Proposed"). Üniversite, bölüm ve özgeçmiş: etu.edu.tr sayfalarının ve YÖK Atlas'ın arama sonuçlarındaki özetleri; sayfalar bu ortamdan doğrudan açılamadı.
- **Doğrulama:** İki dil, iki tema, 375, 768 ve 1280 px; demo ve dil testleri; betik hatası ve taşma yok
- **Yapılmayan:** Ekip üyelerinin onayı alınmadı; dış bağlantılar açılarak denenmedi
- **Bekleyen insan kararı:** Metnin ve ekip bilgisinin onayı, ardından yayın
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0007
- **Tarih:** 23.12.2026
- **İstek:** Ekip şemasında tam adların gösterilmesi (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; kişi adları herkese açık sayfaya girer, yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `52b8f41` (LOG-0006, sahibin onayıyla yayınlandı); head bu kaydı içeren commit
- **Yapılan:** Yedi kişinin tam adı sahibin verdiği listeden yazıldı; listede olmayan bir kişi ön adla kaldı
- **Doğrulama:** İki dil, 375, 768 ve 1280 px; dil ve taşma testleri
- **Yapılmayan:** Kişilerin onayının alındığı doğrulanmadı
- **Bekleyen insan kararı:** Kişilerin onayı ve yayın
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0008
- **Tarih:** 23.12.2026
- **İstek:** "Özgür olarak yayınla" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; kişi adı herkese açık sayfaya girer, insan onayı alındı
- **Dal / PR:** `claude/quantum-diagrams` → `main`, PR yok
- **Base:** `fde2fb8` (LOG-0007, sahibin onayıyla yayınlandı); head bu kaydı içeren commit
- **Yapılan:** Ekip şemasında "Elif Naz", "Elif Naz Özgür" oldu
- **Doğrulama:** İki dil, 375, 768 ve 1280 px; demo, dil ve taşma testleri
- **Yapılmayan:** Yok
- **Bekleyen insan kararı:** Yok
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0009
- **Tarih:** 23.12.2026
- **İstek:** "clinassure çok yüzeysel kalmış" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; herkese açık içerik, insan onayı alındı
- **Dal / PR:** `claude/arayuz-iyilestirme` → `main`, PR yok
- **Base:** `e7070e3`; head bu kaydı içeren commit
- **Yapılan:** ClinAssure demosu üç kurgusal dosya, altı kanıt, dört karar ve sonuç karşılaştırmasından oluşan bir senaryoya dönüştü; Türkçe ve İngilizce
- **Doğrulama:** 12 dosya-karar çifti, iki dil, iki tema, 1280, 768 ve 390 px; betik hatası, taşma ve İngilizcede kalan Türkçe metin yok
- **Yapılmayan:** Klinik uzman okuması, kullanıcı testi
- **Bekleyen insan kararı:** Yok; yayın onayı "ClinAssure'u yayınla" ile verildi
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0010
- **Tarih:** 23.12.2026
- **İstek:** "eğitim amaçlı company confidental olarak güncelleyelim" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `9f4ba0e` (LOG-0009, yayında); head bu kaydı içeren commit
- **Yapılan:** Demo uyarısına ve README'ye Türkçe ve İngilizce "eğitim amaçlı" ifadesi eklendi; "company confidential" cümlesi değişmedi
- **Doğrulama:** İki dil; demo, dil ve taşma testleri
- **Yapılmayan:** Hukuki inceleme
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0011
- **Tarih:** 23.12.2026
- **İstek:** Uyarının "gizli" yerine demoların tanıtım amaçlı olduğunu, araştırmanın sürdüğünü ve ürüne dönüşmediğini söylemesi (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `58def40` (LOG-0010, yayında); head bu kaydı içeren commit
- **Yapılan:** Demo uyarısı ve README'deki aynı metin Türkçe ve İngilizce yeniden yazıldı; "company confidential" kaldırıldı
- **Doğrulama:** İki dil; demo, dil ve taşma testleri
- **Yapılmayan:** Hukuki inceleme
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0012
- **Tarih:** 23.12.2026
- **İstek:** Demolara proje sorumlusunun adının eklenmesi (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; herkese açık sayfada kişi adı, yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `ed265e4` (LOG-0011, yayında); head bu kaydı içeren commit
- **Yapılan:** Explainable Cybersecurity ve Quantum Reliability demolarına, sahibin verdiği adlarla "Proje sorumlusu" satırı eklendi; Türkçe ve İngilizce
- **Doğrulama:** İki dil; demo, dil ve taşma testleri
- **Yapılmayan:** Emotional Gossip ve ClinAssure; adlar henüz bildirilmedi
- **Bekleyen insan kararı:** Kalan iki ad; yayın onayı "tamam yayınla" ile verildi
- **Düzeltme:** `9c95bf6`, `58def40`, `2d471fb`, `ed265e4` ve `a0fd5a8` commit mesajlarındaki `Refs: LOG-0009` ve oturum bağlantısı yanlıştır; doğru kayıtlar ilk ikisi için LOG-0010, sonraki ikisi için LOG-0011, sonuncusu için LOG-0012'dir
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0013
- **Tarih:** 23.12.2026
- **İstek:** Emotional Gossip proje sorumlusunun adının eklenmesi (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; herkese açık sayfada kişi adı, yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `67b03d3` (LOG-0012, yayında); head bu kaydı içeren commit
- **Yapılan:** Emotional Gossip demosuna sahibin verdiği adla "Proje sorumlusu" satırı eklendi; Türkçe ve İngilizce
- **Doğrulama:** İki dil; demo, dil ve taşma testleri
- **Yapılmayan:** ClinAssure; ad henüz bildirilmedi
- **Bekleyen insan kararı:** ClinAssure sorumlusu; `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0014
- **Tarih:** 23.12.2026
- **İstek:** Ekip şemasında bir unvanın "Software & Systems engineering R&D lead" olması (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Düşük; yayın öncesi insan onayı gerekir
- **Dal / PR:** `claude/quantum-diagrams`, PR yok
- **Base:** `fc404ad` (LOG-0013, yayında); head bu kaydı içeren commit
- **Yapılan:** İngilizce unvan istenen metinle, Türkçesi "Yazılım ve sistem mühendisliği Ar-Ge lideri" olarak değişti
- **Doğrulama:** İki dil; demo, dil, ekip sayfası ve taşma testleri
- **Yapılmayan:** Yok
- **Bekleyen insan kararı:** `main`'e alınıp yayınlanması
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli

## LOG-0015
- **Tarih:** 23.12.2026
- **İstek:** "CheckClin'i yayınla" (depo sahibi, sohbet üzerinden)
- **Risk / otonomi:** Orta; herkese açık içerik, insan onayı alındı
- **Dal / PR:** `claude/arayuz-iyilestirme` → `main`, PR yok
- **Base:** `5e877b7`; head bu kaydı içeren commit
- **Yapılan:** ClinAssure demosunun görünen adı CheckClin oldu; `?tab=checkclin` eklendi, eski `?tab=clinassure` bağlantısı korundu
- **Doğrulama:** Beş sekme, iki dil, 1280 ve 390 px; iki bağlantı; betik hatası ve taşma yok
- **Yapılmayan:** Kod içi `clinassure` kimlikleri ve eski kayıtlar değiştirilmedi
- **Bekleyen insan kararı:** Yok
- **Durum:** EVIDENCE_READY
- **Bağımsız inceleyici:** Atanmadı
- **Geri alma:** Commit'i `git revert` ile geri almak yeterli
