# Project Plan — research-lab-demo

**Sürüm:** 1.0 · **Tarih:** 24 Aralık 2026 (Europe/Istanbul) · **Durum:** yürütme ve kabul planı taslağı.

[Görev panosu](TASK_BOARD.md) · [Product backlog](PRODUCT_BACKLOG.md) · [Geçmiş kapanış kayıtları](COMPLETED_WORK.md)

## 1. Amaç ve kapsam

Gossip, Explainable Cybersecurity, CheckClin ve Quantum Reliability araştırma fikirlerini kamuya açık görsel demo üzerinden anlaşılır kılmak.

Dört demo modülü, yayılım ve müdahale kontrolleri, model kanıt/karar akışı, kübit yedekliliği/maliyet gösterimi, Hakkımızda bağlantısı, dil geçişi ve kaynak/yayın eşlemesi.

## 2. Mevcut temel çizgi

Kaynak: [cigdemavci/research-lab-demo @ d35bb804521f](https://github.com/cigdemavci/research-lab-demo/tree/d35bb804521fcf16b5e285b731d8a7b84071eb3f). Güncel backlog ve açık issue/PR kayıtları planın dayanağıdır. Yeni bir plan dosyasının eklenmesi mevcut araştırma, test, deployment veya insan onayının tamamlandığını göstermez.

## 3. Çıktılar ve kabul

Dört demo modülü için etkileşim ve TR/EN kabul matrisi; erişim/yayın kapsamı kontrolü ve açık kusur kayıtları.

- Her işin requirement/backlog kaydı ve takip issue’su bağlantılıdır.
- Sonuç, girdi/ortam ve commit/revision ile birlikte kaydedilir; başarısız sonuç veya eksik kanıt açık tutulur.
- Riskli politika, test kilidi veya runtime değişikliği gerekiyorsa kendi yetki ve inceleme sürecinden geçer.
- Bir iş ancak kabul ölçütü karşılanıp gerekli inceleme/kapanış kanıtı kaydedildiğinde Done olur.

### PLAN-VERIFY-01

Gossip, Explainable Cybersecurity, CheckClin ve Quantum Reliability modüllerini; yayılım kontrolleri, dört müdahale, üç kurgusal model dosyasının kanıt/karar akışı ve kübit yedekliliği/maliyet gösterimini test et. Hakkımızda bağlantısını ve TR/EN dil geçişini doğrula; temsili senaryoların gerçek deney veya klinik karar olarak sunulmadığını kontrol et. Sonuçları ortam, revision ve ekran/koşu kanıtıyla kaydet; başarısız senaryoları kusur issue’suna bağla.

Bu doğrulama işi mevcut README kapsamından türetilen yeni plan kaydıdır. İlk plan önceliği P1, etki Minor, kritiklik Orta; efor iş sahibiyle senaryo sayısı netleştirilince tahmin edilir. Takip: [#3](https://github.com/cigdemavci/research-lab-demo/issues/3).

## 4. Kilometre taşları ve bağımlılıklar

| Kapı | İş paketi | Hedef / zamanlama | Önkoşul | Takip | Çıkış kanıtı |
| --- | --- | --- | --- | --- | --- |
| M1 | Demo ve süreç kapsamını sabitle | İlk inceleme dilimi; takvim TBD | README ve güncel demo revisionı | [#1](https://github.com/cigdemavci/research-lab-demo/pull/1) | Gösterilen davranış ve temsili sonuç sınırları açık |
| M2 | Kabul senaryolarını yürüt | M1 sonrası | Senaryo matrisi, test ortamı ve sorumlu | [#3](https://github.com/cigdemavci/research-lab-demo/issues/3) | Etkileşim, açıklama ve çalıştırma/yayın kaynakları için kanıt |
| M3 | Bulguları gider ve yayın adayını incele | M2 sonrası | Açık kusurların kapsam/öncelik kararı | [#3](https://github.com/cigdemavci/research-lab-demo/issues/3) | Başarısız senaryolar yeniden kontrol edilmiş; reviewable kayıt hazır |
| M4 | Bakım ve değişiklik izlenebilirliği | Yeni değişikliklerde | Kabul edilmiş kaynak/yayın revisionı | [#3](https://github.com/cigdemavci/research-lab-demo/issues/3) | Pano, plan ve backlog aynı değişikliği gösteriyor |

## 5. Sorumluluk, kapasite ve efor

Mevcut GitHub assignee kayıtları panoya taşınır. Atanmamış işler atanmamış bırakılmıştır; belge yeni bir kişiye iş yükü atamaz. İş sahibi uygulama ve kanıtı, bağımsız inceleyici kabul incelemesini, proje/lab sorumlusu kapsam ve kaynak kararını üstlenir; isimler mevcut atama veya ayrı kayıtla teyit edilir.

Backlogdaki kişi-gün aralıkları ilk planlama tahminidir. Takvim süresiyle aynı değildir; veri/donanım erişimi, inceleme ve onay beklemesi ayrıca değerlendirilir. Birbiriyle örtüşen issue–PR, üst plan–alt iş ve aynı bulgu kayıtlarının eforu iki kez toplanmaz. Kaynakta olmayan efor, bütçe, son tarih ve kapasite TBD bırakılır.

## 6. Risk ve karar kaydı

| Risk / belirsizlik | Plan içindeki karşılığı |
| --- | --- |
| Görsel demo ile iç araştırma uygulamasının veya ampirik sonuçların birbirine karıştırılması. | Kabul kanıtı ve iddia sınırı kaynak revisionı ile birlikte incelenir. |
| Sorumlu veya kapasite teyit edilmemiş iş | Ready’ye alınmadan sahibi ve uygulanabilir zaman dilimi belirlenir. |
| Üst/alt proje, veri veya dış kaynak bağımlılığı | Engel issue’da kaydedilir; plan kaydı çalışmayı tamamlandı saymaz. |
| Önceki dokümanın değişmesi veya PR’ın kapanması | Güncel branch/issue durumu okunur; kaynak ve linkler aynı değişiklikte güncellenir. |

## 7. Yürütme ve bakım

Her çalışma diliminin başında Ready işleri ve engeller gözden geçirilir. Bir iş başlatılınca issue kaydı ve pano; kapsam/öncelik değişince backlog ve plan; teslimde ise ilgili PR/kanıt bağlantısı güncellenir. İnceleme ve kapanış gereklilikleri mevcut depo kurallarıyla yürütülür. Bu Markdown panosu için otomatik GitHub Projects veya otomatik senkronizasyon kurulmuş değildir.

## Değişiklik kaydı

| Tarih | Değişiklik | Kanıt sınırı |
| --- | --- | --- |
| 2026-12-24 | Projeye özel plan, görev panosu ve ilgili issue eşlemeleri eklendi. | Kaynak iş durumları, gereksinimler ve önceki ayrıntılı planlar korundu; yeni ürün/test/onay sonucu üretilmedi. |
