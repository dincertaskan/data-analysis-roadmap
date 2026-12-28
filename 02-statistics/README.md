# 02 - Statistics: Olist Verisiyle İstatistiksel Analiz

Bu klasör, 9 aylık Veri Bilimi ve Yapay Zekâ yol haritasının ikinci aşaması olan **istatistik** çalışmalarını içerir. `01-data-analysis` aşamasında geç teslim edilen siparişlerin daha düşük puan aldığı görülmüştü. Burada bu farkın rastlantıyla açıklanıp açıklanamayacağı, ne kadar büyük olduğu ve ne kadar kesin tahmin edildiği inceleniyor.

İlk üç notebook Kaggle'daki **Brazilian E-Commerce Public Dataset by Olist** verisini, dördüncüsü simüle edilmiş veriyi kullanır.

## Özet

| Notebook | Soru | Yöntem | Sonuç |
|---|---|---|---|
| `01_hypothesis_testing.ipynb` | Geç teslim edilen siparişler farklı puan alıyor mu? | Welch t-testi, Mann-Whitney U, Cohen's d | Evet, ortalama 2,02 puan daha düşük |
| `02_chi_square_test.ipynb` | Gecikme oranı eyalete göre değişiyor mu? | Ki-kare bağımsızlık testi | Evet, en yüksek oran AL eyaletinde (%21,41) |
| `03_confidence_intervals.ipynb` | Puan farkını ne kadar kesin biliyoruz? | %95 güven aralığı | Fark 1,98 ile 2,06 puan arasında |
| `04_ab_testing.ipynb` | Yeni tasarım dönüşümü değiştiriyor mu? | Güç analizi, iki oran z-testi | Evet, 1,56 puanlık artış (simülasyon) |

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
* **Sonuç ve İş Açısından Yorum:** H₀ reddedilir, gecikme oranı eyaletlere göre değişir. Oranı yüksek eyaletlerde tahmini teslimat süreleri gözden geçirilebilir. Daha çok müşteriyi etkilemek için ise RJ'ye öncelik verilebilir. Test, farkın nedenini göstermez.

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

## Sınırlılıklar

* **İlişki, nedensellik değildir:** Olist verisi gözlemseldir. Ürün kalitesi, satıcı veya teslimat mesafesi gibi etkenler hem gecikmeyi hem de puanı etkiliyor olabilir.
* **Değerlendirmesi olmayan siparişler:** Puan sonuçları yalnızca değerlendirme yapılan siparişleri temsil eder.
* **Az siparişli eyaletler:** Bu eyaletlerin oranları birkaç siparişle bile belirgin biçimde değişebilir. Örneğin RR'de yalnızca 41 sipariş vardır.

## Nasıl Çalıştırılır?

1. Kaggle'dan "Brazilian E-Commerce Public Dataset by Olist" veri setini indirip CSV dosyalarını ana dizindeki `data/raw/olist/` klasörüne koyun. Veriler boyutları nedeniyle depoya eklenmemiştir.
2. Gerekli kütüphaneleri kurun:
   ```
   pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
   ```
3. Notebook'ları `notebooks/` klasöründen açıp hücreleri sırayla çalıştırın.
