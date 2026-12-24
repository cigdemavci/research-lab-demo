# Research Lab Demo kalite modeli

- **Belge durumu:** Kalite modeli adayı; ürün kabulü veya kapı onayı değildir.
- **Değerlendirme durumu:** `NOT_EVALUATED` — aşağıdaki tüm kısıtlar; bu belge değişikliği çalıştırma kanıtı içermez.
- **İncelenen kaynak:** [cigdemavci/research-lab-demo@d91e97ac527e](https://github.com/cigdemavci/research-lab-demo/tree/d91e97ac527e1a8db4be903e79eff2f4371fa3fa) (`main`)
- **Kaynak commit / tree:** `d91e97ac527e1a8db4be903e79eff2f4371fa3fa` / `aeaa46d811a223a9678635aa3753247971618761`
- **Hazırlandı:** 2026-12-24
- **Gezinme:** [README](../../README.md)

## Amaç ve mevcut olgunluk

Gossip, Explainable Cybersecurity, CheckClin ve Quantum kavramlarının kamuya açık gösterimi; içerik sınırı, erişilebilir etkileşim ve tutarlı gezinme.

Ana dal etkileşimli tek HTML sayfası ve tasarım notları içerir. Bu araştırma anlatımıdır; ölçülmüş klinik etki, güvenlik operasyonu veya gerçek deney verisi değildir. Mevcut tasarım notu kullanıcı çalışması yapılmadığını açıklar. Otomatik test paketi bulunmaz.

## Kaynak önceliği ve ilgili çalışmalar

[README](../../README.md), [index.html](../../index.html) ve [tasarım ilkeleri](../tasarim-ilkeleri.md) kullanılır. Tasarım kararları olan 16 px gövde, 13 px alt sınır, 44 px düğme, 4.5:1 metin kontrastı ve 5 saniyede durma hedefleri korunur; bunlar bu belgeyle ölçülmüş veya WCAG uygunluğu kanıtlanmış olmaz.

Güncel ana dalda incelenen açık PR'lar: [PR #4 — docs: tailor applicable standards and regulations](https://github.com/cigdemavci/research-lab-demo/pull/4); [PR #1 — docs: project-specific process tailoring](https://github.com/cigdemavci/research-lab-demo/pull/1). Bu dallardaki uygulama, eşik veya test beyanları ana dalın kabul kanıtı değildir. İş listesi/pano/plan artık ana daldadır; BREQ-* önerileri taslak/onaysız statüsünü korur.

## Kalite modelinin uyarlanması ve yorum

Bu özgün proje uyarlaması [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html) ürün kalite modeli ve [ISO/IEC 25023:2016](https://www.iso.org/standard/35747.html) ölçüm bağlamının kamuya açık açıklamalarından esinlenir. Standart metni kopyalanmaz ve uygunluk iddiası kurulmaz. Seçilen nitelikler projenin ilgili kaygılarını kapsar; standardın tümünü uygulama iddiası taşımaz. Eşikler depo kaynağına veya açıkça önerilmiş protokole dayanır; ISO'ya atfedilen hayalî sayılar değildir.

Eşik kökeni ile sonuç ayrı alanlardır: **existing**, kaynakta bulunan koşulu ve varsa özgün taslak statüsünü korur; **proposed**, normal proje incelemesine sunulan yeni ölçülebilir hedeftir; **calibration-required**, kabul hükmünden önce iş yükü/eşik/referans için gerekçeli protokol gerektiğini belirtir. Test dosyasına bağlantı çalıştırılabilir doğrulama kodunun varlığını gösterir, başarılı sonuç değildir. **PLANNED**, sonucu sunulmamış doğrulamayı açıkça işaretler.

## Kalite nitelikleri

| ID | Nitelik | Kritiklik | Proje gerekçesi |
| --- | --- | --- | --- |
| <a id="rld-qa-01"></a>RLD-QA-01 | Sentetik içerik ve sınır dürüstlüğü | Kritik | Özellikle klinik ve güvenlik anlatımı gerçek hizmet veya hasta kararı gibi sunulmamalıdır. |
| <a id="rld-qa-02"></a>RLD-QA-02 | Görsel okunabilirlik ve erişilebilirlik | Yüksek | Araştırma anlatımı klavye, dar ekran ve görünür odakla erişilebilir olmalıdır. |
| <a id="rld-qa-03"></a>RLD-QA-03 | Hareket kontrolü | Yüksek | Otomatik animasyon bilgiye erişimi veya kullanıcı tercihlerini bozmamalıdır. |
| <a id="rld-qa-04"></a>RLD-QA-04 | Gezinme ve etkileşim doğruluğu | Yüksek | Paylaşılabilir sekme, eski alias ve diagram seçenekleri tutarlı durum üretmelidir. |
| <a id="rld-qa-05"></a>RLD-QA-05 | Dil ve tema tutarlılığı | Yüksek | Dil/tema geçişleri kavram anlamını, seçili durumu veya uyarıları kaybetmemelidir. |
| <a id="rld-qa-06"></a>RLD-QA-06 | Gösterge ve hata bütünlüğü | Yüksek | Örnek sayılar açık kapsamlı olmalı; geçersiz/boş sonuçlar başarı gibi gösterilmemelidir. |
| <a id="rld-qa-07"></a>RLD-QA-07 | Bakım ve kaynak kullanımı | Orta | Tek dosyadaki değişiklikler diğer sekmeleri kırmadan tanımlı ortamda değerlendirilebilmelidir. |

## Ölçülebilir kalite kısıtları

### RLD-QC-01

- **Nitelikler ve iz:** [RLD-QA-01](#rld-qa-01). [README](../../README.md), [index.html](../../index.html)
- **Metrik, birim ve kapsam:** Dört demo için kapsam açıklaması görünürlüğü; gerçek hasta/kişi/kurum verisi veya gerçek karar iddiası sayısı.
- **Kabul koşulu:** 4/4 demo veya sürekli görünür ortak açıklama temsili kapsamı belirtir; gerçek kişisel veri ve gerçek klinik/güvenlik karar yetkisi iddiası 0.
- **Eşik kökeni:** existing — demo sınırı; görünürlük ölçütü proposed.
- **Doğrulama ve kanıt:** PLANNED: her demo, iki dil ve dar/geniş ekran içerik incelemesi. Kurgusal kanıt kartı gerçek klinik kanıt sayılmaz.
- **Sorumlu roller:** İçerik sahibi; alan inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-02

- **Nitelikler ve iz:** [RLD-QA-02](#rld-qa-02). [tasarım ilkeleri](../tasarim-ilkeleri.md)
- **Metrik, birim ve kapsam:** Hesaplanan CSS yazı/düğme ölçüsü (px), metin kontrastı oranı; her dil ve tema.
- **Kabul koşulu:** Gövde 16 px, en küçük arayüz yazısı ≥13 px; düğme hedefi ≥44 px; normal metin kontrastı ≥4.5:1. Bunlar mevcut ürün tasarım seçimleridir; genel standardın bütününü karşılama iddiası değildir.
- **Eşik kökeni:** existing — tasarım hedefleri; NOT_EVALUATED.
- **Doğrulama ve kanıt:** PLANNED: hesaplanan stil, gerçek foreground/background eşleşmesi ve dar/geniş ekran ölçümü; kanvas metni ve dinamik durumlar ayrıca incelenir.
- **Sorumlu roller:** Arayüz sahibi; erişilebilirlik inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-03

- **Nitelikler ve iz:** [RLD-QA-02](#rld-qa-02). [tasarım ilkeleri](../tasarim-ilkeleri.md), [index.html](../../index.html)
- **Metrik, birim ve kapsam:** Temel gezinme/kontrol akışlarının klavye tamamlanma oranı (%); görünmez odak/odak tuzağı sayısı.
- **Kabul koşulu:** Temel akışların %100'ü klavyeyle erişilebilir; görünür odak ve çalışan 'İçeriğe geç' bağlantısı; odak tuzağı 0. Durum ve önemli grafik bilgisi yalnız renge bağlı olmamalı.
- **Eşik kökeni:** existing — odak/skip tasarım hedefi; tam akış kapsamı proposed.
- **Doğrulama ve kanıt:** PLANNED: sekmeler, başlat/durdur, diagram seçimi, ayrıntı ve node inspector için klavye walkthrough; erişilebilir isim/rol kontrolü.
- **Sorumlu roller:** Erişilebilirlik inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-04

- **Nitelikler ve iz:** [RLD-QA-03](#rld-qa-03). [tasarım ilkeleri](../tasarim-ilkeleri.md)
- **Metrik, birim ve kapsam:** Arka planın otomatik çalışma süresi (s); kullanıcı durdurduktan sonraki otomatik ilerleme sayısı.
- **Kabul koşulu:** Süs arka planı kendiliğinden en geç 5 s'de durur; yeniden başlatma kullanıcı kontrolündedir. Kullanıcı durdurduğu döngüde yeni otomatik ilerleme 0.
- **Eşik kökeni:** existing — 5 s tasarım kararı; durdurma kapsamı proposed.
- **Doğrulama ve kanıt:** PLANNED: ilk yükleme zaman ölçümü, arka plan tekrar başlat/durdur ve sekme geçişi; reduced-motion tercihinde gerekli olmayan hareket ayrı kontrol edilir.
- **Sorumlu roller:** Arayüz geliştiricisi; erişilebilirlik inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-05

- **Nitelikler ve iz:** [RLD-QA-04](#rld-qa-04). [index.html](../../index.html): switchTab ve URL durumu
- **Metrik, birim ve kapsam:** URL/sekme uyuşmazlığı ve eski alias yanlış hedef sayısı; her geçerli sekme ve geçersiz parametre.
- **Kabul koşulu:** Her geçerli paylaşım bağlantısı doğru sekmeyi açar; clinassure alias'ı CheckClin'e gider; geçersiz değer açık/kararlı varsayılana döner. Sekme değişiminde eski demoda gizli ilerleme amaç dışı sürmez.
- **Eşik kökeni:** proposed — mevcut gezinme için kabul sözleşmesi.
- **Doğrulama ve kanıt:** PLANNED: doğrudan bağlantı, yenileme, ileri/geri ve sekme değiştirme matrisi; başlangıç ile geri dönülen durumlar incelenir.
- **Sorumlu roller:** Arayüz geliştiricisi; test inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-06

- **Nitelikler ve iz:** [RLD-QA-04](#rld-qa-04), [RLD-QA-02](#rld-qa-02). [tasarım ilkeleri](../tasarim-ilkeleri.md), [index.html](../../index.html)
- **Metrik, birim ve kapsam:** Bilgiye erişmek için açılan kademeli ayrıntı düzeyi; diagram türü/başlık uyumu.
- **Kabul koşulu:** Mevcut tasarım ilkesi en çok 2 kademeli ayrıntı düzeyi; data/activity/network/architecture seçimi kendi başlık ve içeriğini gösterir; yanlış diagram/etiket eşleşmesi 0.
- **Eşik kökeni:** existing — iki düzey hedefi; eşleşme ölçütü proposed.
- **Doğrulama ve kanıt:** PLANNED: kapalı başlangıçtan her ayrıntı ve diagram türüne geçiş; klavye ve ekran okuyucu adlarının kontrolü.
- **Sorumlu roller:** İçerik/arayüz sahibi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-07

- **Nitelikler ve iz:** [RLD-QA-05](#rld-qa-05). [index.html](../../index.html): TR/EN ve tema
- **Metrik, birim ve kapsam:** Temel kullanıcı metninde çevrilmemiş/yanlış dil sayısı; seçimlerin kaybolma sayısı.
- **Kabul koşulu:** İki dilde temel kontrol/uyarılar %100 doğru dilde; tema/dil değiştirme senaryo ve kullanıcı seçimlerini kaybetmez; kaydedilen tema seçimi sonraki açılışta tutarlı uygulanır.
- **Eşik kökeni:** proposed.
- **Doğrulama ve kanıt:** PLANNED: 2 dil × 2 tema × 4 demo, ilk açılış ve tekrar açılış matrisi; cihaz tema tercihi ve kullanıcı seçimi önceliği kontrolü.
- **Sorumlu roller:** İçerik sorumlusu; arayüz geliştiricisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-08

- **Nitelikler ve iz:** [RLD-QA-06](#rld-qa-06). [index.html](../../index.html)
- **Metrik, birim ve kapsam:** Yerleşik senaryo/kontrol sınırlarında NaN/Inf/boş ana sonuç ve yakalanmamış hata sayısı.
- **Kabul koşulu:** NaN/Inf/boş ana sonuç ve uncaught error 0; oran/olasılık gösteriminde tanımlı [0,1] veya [0,100]% sınırları korunur. Eksik kanıt kesin onay diye gösterilmez.
- **Eşik kökeni:** proposed.
- **Doğrulama ve kanıt:** PLANNED: dört demoda min/max kontrolleri, reset, adım, durdur/başlat ve kanıt seçenekleri; konsol ve metin sonuçlarının birlikte kontrolü.
- **Sorumlu roller:** Arayüz/model geliştiricisi; test inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-09

- **Nitelikler ve iz:** [RLD-QA-07](#rld-qa-07), [RLD-QA-02](#rld-qa-02). [index.html](../../index.html), [tasarım ilkeleri](../tasarim-ilkeleri.md)
- **Metrik, birim ve kapsam:** Kayıtlı dar/geniş viewport'ta erişilemeyen ana kontrol, örtüşen bilgi ve kırık yerel bağlantı sayısı.
- **Kabul koşulu:** Ana kontrol erişim engeli, kritik metin örtüşmesi ve kırık yerel belge hedefi 0; büyütmede temel akış korunur. Kullanıcı çalışması olmadan öğrenme/üstünlük iddiası kurulmaz.
- **Eşik kökeni:** proposed.
- **Doğrulama ve kanıt:** PLANNED: desteklenen tarayıcı/viewport/zoom matrisi ve belge bağlantı kontrolü; tasarım notunun kullanıcı testi yapılmadığı sınırı korunur.
- **Sorumlu roller:** Bakım sorumlusu; kullanıcı inceleyicisi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

### RLD-QC-10

- **Nitelikler ve iz:** [RLD-QA-07](#rld-qa-07), [RLD-QA-03](#rld-qa-03). [index.html](../../index.html)
- **Metrik, birim ve kapsam:** İlk etkileşim ve kontrol P95 (ms), frame süresi/bellek; aktif/pasif sekme durumları.
- **Kabul koşulu:** Hedef cihaz, tarayıcı, viewport ve animasyon yükü belirlendikten sonra bütçe dondurulur; kalibre edilmemiş süre veya kullanıcı memnuniyeti eşiği için PASS yok.
- **Eşik kökeni:** calibration-required.
- **Doğrulama ve kanıt:** PLANNED: sabit dört senaryo ve boşta sekme ile pilot; ürün sahibi hedefi kabul ölçümünden önce belirler, test inceleyicisi protokolü onaylar.
- **Sorumlu roller:** Performans sorumlusu; ürün sahibi.
- **Mevcut sonuç:** `NOT_EVALUATED`.

## Güncel mimari ve iş planı bağlantıları

[PRODUCT_BACKLOG.md](../../PRODUCT_BACKLOG.md), [PROJECT_PLAN.md](../../PROJECT_PLAN.md), [TASK_BOARD.md](../../TASK_BOARD.md) ve [COMPLETED_WORK.md](../../COMPLETED_WORK.md) güncel planlama kaynaklarıdır. İşin listelenmesi veya önceki belge teslimi ürünün kalite koşullarını geçtiği anlamına gelmez.

[PLAN-VERIFY-01](../../PROJECT_PLAN.md#plan-verify-01) mevcut demo/gezinti ve yayın kanıtı işini tanımlar; RLD-QC-01, RLD-QC-05..09 ile ilişkilidir. İlgili kaynak issue [#3](https://github.com/cigdemavci/research-lab-demo/issues/3) inceleme/kanıt işi olarak açık kapsamda tutulur; bu belge issue'yu kapatmaz.

## Ölçüm, inceleme ve değişiklik akışı

1. Gereksinim sahibi bu görünümü kaynak baseline ve açık değişikliklerle uzlaştırır. Mevcut ID'ler, daha sıkı koşullar ve projeye özgü kapılar önceliğini korur; yeni hedef eski koşulu sessizce gevşetmez.
2. Kanıt üreticisi revizyonu, iş yükü/sentetik veri manifestini, ortamı, ölçüm sınırını ve beklenen oracle'ı dondurur. Kalibrasyon gerektiren öğe, protokol/eşik mevcut proje sürecinde incelenene kadar değerlendirilmemiş kalır.
3. Kayıt QC ID, commit SHA, run kimliği/tarihi, araç/model/konfigürasyon sürümleri, birim, örnek sayısı/payda, ölçülen değer, başarısızlıklar ve kanıt yerini içerir. Belirsizlik ve eksik önkoşul açık yazılır. Kanıt yalnız projenin izin verdiği yerde tutulur; özel veri, sır veya yasaklanmış rapor depoya eklenmez.
4. Proje sürecinin gerektirdiği bağımsız inceleyici, kaydın bu kapsamı gerçekten desteklediğini denetler. Yalnız eşleşen kanıtla PASS; gözlenen ihlalde FAIL; çözülmemiş önkoşulda BLOCKED; ölçüm yoksa NOT_EVALUATED kullanılır. Geçmiş sonuç veya ilgili PR'ın yeşil olması bu revizyonun sonucu değildir.
5. Kritik koşul yüksek ortalama kalite puanıyla telafi edilmez. Kritik ihlal mevcut proje kapısında ilgili iddiayı/kullanımı engeller; dokümanın yayımlanması operasyonel kullanımı onaylamaz.
6. Gereksinim, iş yükü, oracle, sınır veya uygulama değişikliği etkilenen QA/QC ID'lerini mevcut issue/PR'a bağlar ve kanıtı yeniler. Taslak iş listesi kaydı normal karar alınana kadar taslak kalır. Bu belge rol sorumluluğu tanımlar; kişiye iş atamaz veya yeni iş kaydı uydurmaz.

## Kalibrasyon ve açık ölçüm kararları

Desteklenen tarayıcı/viewport/zoom ve donanım matrisi önce belirlenir. Gecikme ve kaynak kullanımı pilotu, hedefleri belirlemede kullanılır; insanla kullanılabilirlik çalışması ayrıca amaç, görev ve örneklem gerekçesiyle planlanır. 13 px/44 px/5 s gibi mevcut tasarım kararları sessizce farklı eşiklerle değiştirilmez.

## Ödünleşimler ve yorum sınırları

Daha çok görsel açıklama ilk ekranın yükünü ve hareketi artırabilir; mevcut iki düzeyli gösterim ve durdurma kararları korunur. Dil/tema seçenekleri her kritik durumun iki dil ve iki temada incelenmesini gerektirir. Kullanıcı tercihleri veya tek demo sonucu klinik uygunluk ve öğrenme etkisi kanıtı değildir.

## İncelenen depo kaynakları

- [README.md](../../README.md)
- [index.html](../../index.html)
- [docs/tasarim-ilkeleri.md](../../docs/tasarim-ilkeleri.md)
- [COMPLETED_WORK.md](../../COMPLETED_WORK.md)
- [PRODUCT_BACKLOG.md](../../PRODUCT_BACKLOG.md)
- [PROJECT_PLAN.md](../../PROJECT_PLAN.md)
- [TASK_BOARD.md](../../TASK_BOARD.md)
