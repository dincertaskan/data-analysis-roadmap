# 02 - Statistics: Olist Verisiyle İstatistiksel Analiz

Bu klasör, 9 aylık Veri Bilimi ve Yapay Zekâ yol haritasının ikinci aşaması olan **istatistik** çalışmalarını içerir. `01-data-analysis` aşamasında geç teslim edilen siparişlerin daha düşük puan aldığı görülmüştü. Burada bu farkın rastlantıyla açıklanıp açıklanamayacağı, ne kadar büyük olduğu, ne kadar kesin tahmin edildiği ve başka etkenler hesaba katıldığında geçerliliğini koruyup korumadığı inceleniyor.

`04_ab_testing.ipynb` simüle edilmiş veriyi, diğer notebook'lar Kaggle'daki **Brazilian E-Commerce Public Dataset by Olist** verisini kullanır.

## Özet

| Notebook | Soru | Yöntem | Sonuç |
|---|---|---|---|
| `01_hypothesis_testing.ipynb` | Geç teslim edilen siparişler farklı puan alıyor mu? | Welch t-testi, Mann-Whitney U, Cohen's d | Evet, ortalama 2,02 puan daha düşük |
| `02_chi_square_test.ipynb` | Gecikme oranı eyalete göre değişiyor mu? | Ki-kare bağımsızlık testi, Cramér's V | Evet, ama ilişki zayıf (V = 0,136) |
| `03_confidence_intervals.ipynb` | Puan farkını ne kadar kesin biliyoruz? | %95 güven aralığı | Fark 1,98 ile 2,06 puan arasında |
| `04_ab_testing.ipynb` | Yeni tasarım dönüşümü değiştiriyor mu? | Güç analizi, iki oran z-testi | Evet, 1,56 puanlık artış (simülasyon) |
| `05_bootstrap.ipynb` | Medyan teslimat süresini ne kadar kesin biliyoruz? | Bootstrap güven aralığı | Medyan 10,22 gün [10,18, 10,26] |
| `06_regression.ipynb` | Diğer etkenler sabitken gecikme puanı ne kadar düşürüyor? | Çoklu doğrusal regresyon, sıralı lojistik regresyon | 2,0 puan, kontrollerle neredeyse hiç değişmiyor |

## Veri hazırlığı

İlk üç notebook'ta ortak olarak:

* Yalnızca teslim edilmiş ve teslim tarihi dolu olan **96.470 sipariş** kullanıldı.
* Bir sipariş, tahmini teslim gününden **sonraki bir günde** ulaştıysa geç sayıldı. Tahmini tarihler saat 00:00 olarak kayıtlı olduğu için saat farkına bakmak, söz verilen gün içinde gelen siparişleri de geç gösterirdi.
* Puan analizlerinde (1. ve 3. notebook) birden fazla değerlendirmesi olan siparişlerin puan ortalaması alındı. Değerlendirmesi olmayan siparişler çıkarılınca **95.824 sipariş** kaldı.

---

## 1. `01_hypothesis_testing.ipynb` — Gecikme Müşteri Puanıyla İlişkili mi?

* **Amaç:** Geç ve zamanında teslim edilen siparişlerin puanları arasındaki farkın istatistiksel olarak anlamlı olup olmadığını test etmek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`.
* **Hipotezler (α = 0,05):**
  * **H₀:** İki grubun ortalama puanı eşittir.
  * **H₁:** İki grubun ortalama puanı farklıdır.
* **Neden Bu Yöntemler?**
  * **Welch t-testi** iki ortalamayı karşılaştırır ve grupların varyanslarının eşit olmasını gerektirmez.
  * **Mann-Whitney U testi** sıralamaya dayanır. Puanlar 1-5 arası sıralı değerler olduğu için ikinci bir kontrol olarak kullanıldı.
  * **Cohen's d** farkın büyüklüğünü ölçer. Büyük örneklemlerde çok küçük farklar bile anlamlı çıkabildiği için p-değeri tek başına yeterli değildir.
* **Bulgular:**

  | Grup | Sipariş sayısı | Ortalama puan |
  |---|---|---|
  | Zamanında | 89.443 | 4,29 |
  | Geç | 6.381 | 2,27 |

  * Welch t-testinde t = 100,74 ve p < 0,001 bulundu. Mann-Whitney U testinde de p < 0,001'dir.
  * Cohen's d **1,47**'dir. Genel kabulde 0,8 ve üzeri büyük etki sayılır.
* **Sonuç ve İş Açısından Yorum:** H₀ reddedilir. Fark hem anlamlı hem de pratikte büyüktür. Teslimat performansı, müşteri memnuniyetiyle birlikte takip edilmesi gereken bir göstergedir.

---

## 2. `02_chi_square_test.ipynb` — Gecikme Oranı Eyalete Göre Değişiyor mu?

* **Amaç:** Müşterinin eyaleti ile siparişin geç kalması arasında ilişki olup olmadığını test etmek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_customers_dataset.csv`.
* **Hipotezler (α = 0,05):**
  * **H₀:** Eyalet ile gecikme birbirinden bağımsızdır.
  * **H₁:** Eyalet ile gecikme arasında ilişki vardır.
* **Neden Bu Yöntem?** Eyalet ve gecikme durumu (geç / zamanında) kategorik değişkenlerdir. Ki-kare testi, gözlenen sipariş sayılarını iki değişken bağımsız olsaydı beklenecek sayılarla karşılaştırır.
* **Varsayım Kontrolü:** 54 hücrenin yalnızca 2'sinde beklenen değer 5'in altındadır. Bu, yaygın kullanılan "en fazla %20" sınırının içindedir.
* **Bulgular:**
  * χ² = 1785,79, serbestlik derecesi 26 ve p < 0,001 bulundu.
  * Genel gecikme oranı **%6,77**'dir. En yüksek oranlı beş eyalet:

  | Eyalet | Sipariş sayısı | Gecikme oranı |
  |---|---|---|
  | AL | 397 | %21,41 |
  | MA | 717 | %17,43 |
  | SE | 335 | %15,22 |
  | PI | 476 | %13,87 |
  | CE | 1.279 | %13,76 |

  * RJ'nin oranı (%12,11) bu eyaletlerden düşüktür, ancak 12.350 siparişle geç kalan sipariş sayısı (1.495) çok daha yüksektir.
  * **Etki büyüklüğü:** Cramér's V = **0,136**'dır. Yaygın eşiklere göre (0,1 küçük, 0,3 orta, 0,5 büyük) ilişki **zayıftır**. p-değerinin çok küçük olmasında örneklemin büyüklüğü (96.470 sipariş) etkilidir.
* **Sonuç ve İş Açısından Yorum:** H₀ reddedilir, gecikme oranı eyaletlere göre değişir, ancak eyalet gecikmeyi tek başına güçlü biçimde açıklamaz. Oranı yüksek eyaletlerde tahmini teslimat süreleri gözden geçirilebilir. Daha çok müşteriyi etkilemek için ise RJ'ye öncelik verilebilir. Test, farkın nedenini göstermez.

---

## 3. `03_confidence_intervals.ipynb` — Puan Farkını Ne Kadar Kesin Biliyoruz?

* **Amaç:** Ortalama puanları ve iki grup arasındaki farkı tek bir sayı yerine bir aralıkla tahmin etmek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`.
* **Neden Bu Yöntem?** Hipotez testi fark olup olmadığını söyler, güven aralığı ise farkın olası büyüklüğünü gösterir. Ortalamalar için t dağılımı, fark için Welch yaklaşımı kullanıldı.
* **Bulgular:**

  | Ölçüm | Tahmin | %95 güven aralığı |
  |---|---|---|
  | Tüm siparişlerin ortalama puanı | 4,16 | [4,15, 4,16] |
  | Zamanında teslim edilenler | 4,29 | [4,28, 4,30] |
  | Geç teslim edilenler | 2,27 | [2,23, 2,31] |
  | Fark (zamanında - geç) | 2,02 | [1,98, 2,06] |

  * Geç teslimat grubunun aralığı daha geniştir, çünkü bu grupta daha az sipariş vardır ve puanlar daha dağınıktır.
* **Sonuç ve İş Açısından Yorum:** Farkın aralığı 0'ı içermez, bu da ilk notebook'taki t-testi sonucuyla uyumludur. Aralığın dar olması, yaklaşık 2 puanlık farkın oldukça kesin tahmin edildiğini gösterir.
* **%95 Ne Demek?** Aynı yöntem çok sayıda örneklemde tekrarlansa, hesaplanan aralıkların yaklaşık %95'i gerçek değeri içerir.

---

## 4. `04_ab_testing.ipynb` — A/B Testi Nasıl Planlanır ve Yorumlanır?

> Olist verisinde rastgele atanmış deney grupları yoktur. Bu nedenle veriler **simüle edilmiştir** ve sonuçlar gerçek bir Olist deneyine ait değildir.

* **Amaç:** Yeni bir tasarımın (B) dönüşüm oranını mevcut tasarıma (A) göre değiştirip değiştirmediğini test etme sürecini baştan sona uygulamak.
* **Hipotezler (α = 0,05):**
  * **H₀:** İki grubun dönüşüm oranı eşittir.
  * **H₁:** İki grubun dönüşüm oranı farklıdır.
* **Yapılan İşlemler:**
  1. **Güç analizi:** Dönüşümün %10'dan %11,5'e çıkmasını %80 güçle yakalamak için grup başına **6.687 kullanıcı** gerektiği hesaplandı.
  2. **Simülasyon:** Gerçek dönüşüm oranları A için %10, B için %11,4 alınarak veri üretildi.
  3. **Test:** İki oran z-testi uygulandı ve Wilson yöntemiyle güven aralıkları hesaplandı.
* **Bulgular:**

  | Grup | Dönüşüm | Oran | %95 güven aralığı |
  |---|---|---|---|
  | A (mevcut) | 650 / 6.687 | %9,72 | [%9,03, %10,45] |
  | B (yeni) | 754 / 6.687 | %11,28 | [%10,54, %12,06] |

  * Mutlak fark **1,56 puan**, göreceli artış **%16**'dır (z = 2,93, p = 0,0033).
* **Sonuç ve İş Açısından Yorum:** H₀ reddedilir. Gerçek bir testte bu sonuç B tasarımına geçişi desteklerdi. Karardan önce uygulama maliyeti ve iade oranı gibi diğer metrikler de kontrol edilmelidir.

---

## 5. `05_bootstrap.ipynb` — Medyan Teslimat Süresini Ne Kadar Kesin Biliyoruz?

* **Amaç:** Teslimat süresinin medyanı için güven aralığı hesaplamak. Medyanın standart hatası için ortalamadaki gibi basit bir formül yoktur.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_customers_dataset.csv`.
* **Neden Bu Yöntem?** **Bootstrap**, örneklemden yerine koyarak çok sayıda yeni örneklem çeker ve istatistiği her birinde yeniden hesaplar. Bu yöntem dağılımla ilgili bir varsayım gerektirmez. Teslimat süreleri sağa çarpık olduğu için bu önemlidir.
* **Yapılan İşlemler:**
  * Tek bir yeniden örneklemin yapısı incelendi: Her yeniden örneklemde siparişlerin yaklaşık %63,2'si yer alır, kalan %36,8'i (≈ 1/e) seçilmez.
  * B = 5.000 tekrarla medyan için yüzdelik (percentile) güven aralığı hesaplandı.
  * Yöntem, ortalama için t formülüyle karşılaştırılarak doğrulandı.
  * Zamanında ve geç teslimat arasındaki medyan fark ile 27 eyaletin medyanı için aralıklar hesaplandı. Sonuçlar `scipy.stats.bootstrap` ile karşılaştırıldı.
* **Bulgular:**

  | Ölçüm | Tahmin | %95 bootstrap aralığı |
  |---|---|---|
  | Medyan teslimat süresi | 10,22 gün | [10,18, 10,26] |
  | Ortalama teslimat süresi | 12,56 gün | [12,50, 12,62] (t formülüyle aynı) |
  | Zamanında teslimat medyanı | 9,81 gün | [9,75, 9,86] |
  | Geç teslimat medyanı | 31,25 gün | [31,02, 31,78] |
  | Fark (geç − zamanında) | 21,44 gün | [21,21, 21,97] |

  * Medyanın aralığı (2,1 saat) ortalamanınkinden (2,9 saat) daha dardır, çünkü medyan uç değerlerden daha az etkilenir.
  * Aralık genişliği sipariş sayısı azaldıkça artar: SP'de (40.494 sipariş) aralık [7,18, 7,25], RR'de (41 sipariş) [18,04, 30,11] gündür.
* **Sonuç ve İş Açısından Yorum:** "Siparişlerin yarısı yaklaşık 10 gün içinde teslim edilir" ifadesi güvenle kullanılabilir. Geç kalan bir sipariş, medyanda yaklaşık 3 haftalık ek bekleme anlamına gelir. Az siparişli kuzey eyaletlerinde aralıklar örtüştüğü için kararlar eyalet sıralamasına değil, bölge bazında değerlendirmeye dayandırılmalıdır.

---

## 6. `06_regression.ipynb` — Diğer Etkenler Sabitken Gecikmenin Puana Etkisi

* **Amaç:** Önceki notebook'larda bulunan 2 puanlık farkın eyalet, fiyat, kargo ücreti ve ürün sayısı gibi etkenlerden kaynaklanıp kaynaklanmadığını test etmek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_order_items_dataset.csv`, `olist_customers_dataset.csv`.
* **Neden Bu Yöntemler?**
  * **Çoklu doğrusal regresyon (OLS)**, diğer değişkenler sabitken her değişkenin etkisini tahmin eder. Kontrol değişkenleri adım adım eklenerek gecikme katsayısının nasıl değiştiği izlendi. Standart hatalar, varyansın gruplara göre değişmesine dayanıklı **HC3** yöntemiyle hesaplandı.
  * Fiyat ve kargo ücreti sağa çarpık olduğu için logaritmaları kullanıldı.
  * **Sıralı lojistik regresyon (ordered logit)** puanı 1–5 arası sıralı bir kategori olarak ele alır ve her puanın olasılığını tahmin eder. Doğrusal regresyonun "puanlar arası farklar eşittir" varsayımını gerektirmez.
* **Bulgular:**

  | Model | Gecikme katsayısı | %95 GA | R² |
  |---|---|---|---|
  | Yalnızca gecikme | −2,021 | [−2,061, −1,982] | 0,154 |
  | + Eyalet | −1,997 | [−2,037, −1,958] | 0,156 |
  | + Fiyat ve kargo ücreti | −1,994 | [−2,034, −1,954] | 0,163 |
  | + Ürün sayısı | −2,005 | [−2,044, −1,965] | 0,174 |

  * **Kontroller katsayıyı neredeyse hiç değiştirmedi.** Bu değişkenler gecikmeyle güçlü biçimde ilişkili olmadığı için gecikmenin etkisini "karıştırmıyorlar".
  * **Ürün sayısı:** Siparişteki her ek ürün puanı yaklaşık **−0,28** değiştirir. Çok ürünlü siparişler birden fazla satıcıya ve parçalı teslimata bağımlı hale gelir.
  * **Fiyat ve kargo ücreti:** Kargo ücreti istatistiksel olarak anlamlıdır (p < 0,001), ama iki katına çıksa bile puan yalnızca yaklaşık 0,06 değişir. Fiyatın etkisi sıfıra yakındır. Büyük örneklemde istatistiksel anlamlılık pratik önem anlamına gelmez.
  * **Eyaletler:** 26 eyaletten 6'sı SP'den anlamlı biçimde farklıdır, en büyük farklar PA (−0,15), BA (−0,13) ve RJ'dedir (−0,11). RJ'nin zamanında gelen siparişleri de daha düşük puan alır.
  * **Gecikmenin süresi:** 0-9 gün erken gelen siparişlere göre 1-5 gün geç kalanlar **−1,21**, 6 gün ve üzeri geç kalanlar **−2,45**, 10 günden fazla erken gelenler **+0,13** puan alır.
  * **Sıralı lojistik regresyon:** Gecikmenin odds oranı **0,071**'dir. Yani geç gelen bir siparişin daha yüksek puan alma şansı yaklaşık 14 kat düşer. Tipik bir siparişte en olası puan zamanında teslimatta 5 (%65), geç teslimatta 1'dir (%48). Beklenen puan farkı (−2,00) doğrusal regresyonla aynıdır.
* **Sonuç ve İş Açısından Yorum:** Gecikmenin puana etkisi, incelenen diğer etkenlerden bağımsız olarak yaklaşık 2 puandır. Gecikme tamamen önlenemese bile 6 günün altında tutulması puan kaybını yaklaşık yarıya indirir. Geç siparişlerin puanları ortalama 2,3 civarında toplanmaz, 1 ile 4-5 arasında kutuplaşır. Bu nedenle "geç siparişlerin yarısı 1 puan alıyor" ifadesi ortalamadan daha bilgilendiricidir.

---

## Sınırlılıklar

* **İlişki, nedensellik değildir:** Olist verisi gözlemseldir. Regresyonda eyalet, fiyat, kargo ücreti ve ürün sayısı kontrol edildi, ancak ürün kalitesi, ürün kategorisi ve satıcı gibi etkenler modelde yoktur. Model puandaki değişkenliğin yalnızca %19'unu açıklar.
* **Değerlendirmesi olmayan siparişler:** Puan sonuçları yalnızca değerlendirme yapılan siparişleri temsil eder. Değerlendirmesi olmayan teslim edilmiş siparişlerde gecikme oranı %23,7'dir, yani genel oranın yaklaşık 3,5 katıdır. Bu nedenle gecikmenin puana etkisi olduğundan küçük tahmin edilmiş olabilir.
* **Az siparişli eyaletler:** Bu eyaletlerin oranları birkaç siparişle bile belirgin biçimde değişebilir. Örneğin RR'de yalnızca 41 sipariş vardır.

## Nasıl Çalıştırılır?

Kurulum adımları için ana dizindeki [README](../README.md) dosyasına bakın. Notebook'lar `notebooks/` klasöründedir ve numara sırasıyla okunacak şekilde hazırlanmıştır. `06_regression.ipynb` içindeki sıralı lojistik model yaklaşık 1,5 dakikada çalışır.
