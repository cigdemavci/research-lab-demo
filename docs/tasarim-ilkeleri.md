# Tasarım ilkeleri

Demo sayfasında neyi neden değiştirdik (23.12.2026). Yeni bir demo eklerken de bu tablo kullanılır.

| İlke | Dayanak | Sayfada karşılığı |
| :-- | :-- | :-- |
| İlk ekran sade ve tanıdık olsun | Tuch ve ark. 2012: karmaşıklığın etkisi 17 ms'de bile ölçülüyor; sade ve alışıldık siteler en çok beğeniliyor [1] | Başlık alanı kısaldı, simülasyon yukarı çıktı |
| Tıklanabilen şey belli olsun | NN/g göz izleme çalışması: zayıf ipuçlu sayfalara bakma süresi %22 daha uzun [2] | Her demoda tek dolu düğme; diğerleri belirgin çerçeveli |
| Yazı küçük olmasın | Rello ve ark. 2016: okunabilirlik 18 punto (24 px) civarına kadar artıyor [3] | Gövde 16 px, en küçük arayüz yazısı 13 px |
| Açık zemin seçeneği öne çıksın | Piepenbrock ve ark. 2014: açık zeminde koyu yazıyla düzeltme okuması daha başarılı, fark küçük yazıda büyüyor [4] | İlk açılış cihazın ayarına uyar; kullanıcının seçimi saklanır |
| Önce gerekli olan, ayrıntı istenince | NN/g: kademeli gösterim öğrenmeyi, hızı ve hata oranını iyileştirir; iki düzeyi geçmemeli [5] | Şemalar ve araştırma bağlamı kapalı başlar |
| Süs hareketi dikkat çalmasın | WCAG 2.2.2: kendiliğinden başlayıp 5 saniyeyi aşan hareket durdurulabilmeli [6] | Arka plan 5 saniyede durur, düğmeyle yeniden başlar |
| Herkes kullanabilsin | WCAG 2.2: hedef en az 24 px (AA), metin kontrastı en az 4,5:1 [7] | Düğmeler 44 px, klavye odağı görünür, "İçeriğe geç" bağlantısı var |
| Etkileşim soruya hizmet etsin | 600'den fazla katılımcılı çalışma: etkileşimin miktarı tek başına öğrenmeyi açıklamıyor, niteliği önemli [8] | Aynı işi yapan yinelenen başlatma düğmesi kaldırıldı |

## Sınırlar
- Bu bir hızlı taramadır, sistematik derleme değildir. Kaynaklar özet ve ikincil metinlerden okundu; makaleye alıntılanmadan önce tam metinleri okunmalıdır.
- [2] ve [5] hakemli makale değil, sektör araştırmasıdır.
- 13 px alt sınırı ve 44 px düğme bizim seçimimizdir; [3] daha büyük yazıyı destekler.
- Sayfanın yeni hâli kullanıcılarla denenmedi. "Daha iyi" demek için küçük bir kullanıcı testi gerekir.

## Kaynaklar
1. Tuch, Presslaber, Stöcklin, Opwis, Bargas-Avila (2012), IJHCS 70(11). [Google Research](https://research.google/pubs/the-role-of-visual-complexity-and-prototypicality-regarding-first-impression-of-websites-working-towards-understanding-aesthetic-judgments/)
2. [NN/g: Flat UI Elements Attract Less Attention and Cause Uncertainty](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/)
3. Rello, Pielot, Marcos (2016), Make It Big!, CHI 2016. [doi:10.1145/2858036.2858204](https://doi.org/10.1145/2858036.2858204)
4. Piepenbrock, Mayr, Buchner (2014), Ergonomics. [doi:10.1080/00140139.2014.948496](https://doi.org/10.1080/00140139.2014.948496)
5. [NN/g: Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)
6. [W3C: Understanding SC 2.2.2](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide)
7. [W3C: What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)
8. [Thinking Like a Scientist: Can Interactive Simulations Foster Critical AI Literacy?](https://arxiv.org/abs/2507.21090)
