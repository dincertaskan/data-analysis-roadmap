# 01 - Data Analysis: Olist E-Commerce Veri Analizi

Bu klasör, 9 aylık Veri Bilimi ve Yapay Zekâ yol haritasının ilk aşaması olan **Keşifsel Veri Analizi (EDA)** çalışmalarını içerir. Tüm analizler Kaggle üzerindeki gerçek **Brazilian E-Commerce Public Dataset by Olist** veri seti üzerinde gerçekleştirilmiştir.

## Özet

| Notebook | Soru | Ana bulgu |
|---|---|---|
| `01_data_exploration.ipynb` | Veri nasıl bir yapıda, teslimat ne kadar sürüyor? | Medyan teslimat 10,2 gün, siparişlerin %6,77'si geç |
| `02_data_merging_and_eda.ipynb` | Ciro hangi eyalet ve kategorilerde? | SP tek başına ~6M BRL, ilk 3 eyalet baskın |
| `03_customer_reviews_and_delays.ipynb` | Gecikme puanı etkiliyor mu? | Geç siparişler ortalama 2,02 puan daha düşük |
| `04_delivery_process.ipynb` | Teslimat süresi hangi aşamada geçiyor? | Sürenin %74'ü kargoda, geç siparişlerdeki ek sürenin %87'si kargodan |
| `05_monthly_delays.ipynb` | Gecikme neden bazı aylarda artıyor? | Kargo yavaşlarken vaat edilen süre kısalmış |
| `06_seller_performance.ipynb` | Satıcılar gecikme ve puan açısından nasıl ayrışıyor? | Satıcı gecikmesi riski 3,8 kat artırıyor, ama gecikmelerin çoğu kargodan |
| `07_rfm_segmentation.ipynb` | Müşteriler geri dönüyor mu? | Müşterilerin %97,8'i tek seferlik, 1 yıl içinde geri dönüş %3,3 |

---

## 1. `01_data_exploration.ipynb` — İlk Keşif ve Teslimat Analizi

* **Projenin Amacı:** Ham sipariş verisinin yapısını anlamak, eksik ve hatalı kayıtların kök nedenlerini tespit etmek, tarih formatlarını düzeltmek ve temel teslimat süresi ile aylık sipariş trendlerini incelemek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv` (99.441 satır, 8 sütun).
* **Yapılan İşlemler:**
  * `df.shape`, `df.info()`, `df.describe()` ile ilk veri kontrolü yapıldı.
  * Eksik değerler sayı ve yüzde olarak hesaplandı (`order_status` ile çapraz kontrol edildi).
  * Metin (`str`) olarak okunan 5 tarih sütunu `pd.to_datetime()` ile `datetime` tipine dönüştürüldü.
  * Teslim edilmiş ve teslim tarihi dolu 96.470 sipariş filtrelenerek `delivery_days` (teslimat süresi) ve `delay_days` (tahmini tarihe göre gecikme) sütunları türetildi.
  * Teslimat süresi dağılımı (histogram + KDE) ve aylık sipariş trendi (çizgi grafik) görselleştirildi.
  * Geç teslimat oranı gün bazında hesaplandı. Tahmini tarihler saat 00:00 olarak kayıtlı olduğu için söz verilen gün içinde gelen siparişler geç sayılmadı.
* **Elde Edilen Önemli Bulgular:**
  * `order_approved_at` (160), `order_delivered_carrier_date` (1.783) ve `order_delivered_customer_date` (2.965) sütunlarında eksik değerler bulundu; büyük kısmı iptal veya kargodaki siparişlerden kaynaklanırken `delivered` durumundaki **8 kaydın** teslimat tarihinin boş olması veri kalitesi anomalisi olarak kaydedildi.
  * Ortalama teslimat süresi **12.56 gün**, medyan **10.22 gün** çıktı. En geç teslimatın **209.63 gün** olması nedeniyle dağılım sağa çarpıktır.
  * Teslim edilen siparişlerin **6.534'ü (%6,77)** geç kalmıştır.
  * Siparişler 2017 boyunca düzenli artmış, Kasım 2017'de zirve yapmış ve veri setinin Ağustos 2018 sonunda bitmesi nedeniyle Eylül-Ekim 2018'de ani düşüş göstermiştir.
* **Sonuç ve İş Açısından Yorum:** Dağılım sağa çarpık olduğu için operasyonel raporlamada ortalama yerine **medyan (10.2 gün)** baz alınmalıdır. Ayrıca Olist tahmini teslimat tarihlerini temkinli verdiği için siparişlerin büyük çoğunluğu tahmin edilenden erken teslim edilmektedir (medyan `-11.95` gün).

---

## 2. `02_data_merging_and_eda.ipynb` — Tablo Birleştirme, Eyalet ve Kategori Analizi

* **Projenin Amacı:** İlişkisel e-ticaret tablolarını satır çoğalması (`duplikasyon`) olmadan birleştirmek ve cironun coğrafi ile ürün kategorisi bazındaki dağılımını ortaya çıkarmak.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_customers_dataset.csv`, `olist_order_payments_dataset.csv`, `olist_order_items_dataset.csv`, `olist_products_dataset.csv`, `product_category_name_translation.csv`.
* **Yapılan İşlemler:**
  * `payments` tablosundaki parçalı ödemeler nedeniyle oluşan satır fazlalığını (103.886 satır) önlemek için önce `order_id` bazında `groupby` ile toplam ödeme tutarı alındı (99.440 satır).
  * `LEFT JOIN` (`pd.merge`) ile sipariş, müşteri ve ödeme tabloları 99.441 satır korunarak birleştirildi.
  * Ürünler İngilizce kategori isimleriyle eşleştirildi ve `order_items` tablosuyla birleştirilerek 112.650 satırlık ürün-sipariş tablosu oluşturuldu.
  * Eyalet ve kategori bazında sipariş/ürün sayıları, toplam ciro ve ortalamalar hesaplanıp çubuk grafiklerle görselleştirildi.
* **Elde Edilen Önemli Bulgular:**
  * **SP (São Paulo)** tek başına ~6 milyon BRL ciro ile açık ara liderdir; onu **RJ** (~2.1M BRL) ve **MG** (~1.9M BRL) takip etmektedir.
  * En yüksek ciro getiren ilk iki kategori **`health_beauty`** (~1.26M BRL) ve **`watches_gifts`** (~1.20M BRL) olmuştur. Onları `bed_bath_table`, `sports_leisure` ve `computers_accessories` izlemektedir.
  * **Hesaplama notu:** Eyalet cirosu kargo dahil ödeme tutarı (`payment_value`), kategori cirosu ise kargo hariç ürün fiyatı (`price`) üzerinden hesaplanmıştır. İptal edilen siparişler dahildir.
* **Sonuç ve İş Açısından Yorum:** Cironun büyük kısmı ilk 3 metropol eyaletten gelmektedir. Lojistik ve depo yatırımlarının SP-RJ-MG üçgenine odaklanması teslimat hızını ve ciroyu doğrudan etkiler.

---

## 3. `03_customer_reviews_and_delays.ipynb` — Gecikme ve Müşteri Memnuniyeti Analizi

* **Projenin Amacı:** Tahmini teslimat tarihinden geç teslim edilen siparişler ile müşteri değerlendirme puanları (`review_score`) arasındaki ilişkiyi ölçmek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_order_reviews_dataset.csv`.
* **Yapılan İşlemler:**
  * `reviews` tablosunda tekrar eden `order_id` kontrolü yapıldı (99.224 satırda 98.673 benzersiz sipariş; 551 tekrarlı kayıt).
  * Sipariş bazında ortalama puan alınarak tablo tekilleştirildi ve teslim edilmiş siparişlerle `INNER JOIN` yapılarak 95.824 kayıtlık analiz tablosu oluşturuldu.
  * Geç (`is_late == True`) ve zamanında/erken (`is_late == False`) teslim edilen siparişlerin ortalama ve medyan puanları karşılaştırıldı.
  * Pearson ve Spearman korelasyonları hesaplandı. Puan 1-5 arası sıralı bir değişken olduğu ve gecikme süresinde uç değerler bulunduğu için Spearman de kullanıldı.
  * Siparişler gecikme süresine göre gruplanarak ilişkinin şekli incelendi.
* **Elde Edilen Önemli Bulgular:**
  * Zamanında/erken teslim edilen **89.443** siparişte ortalama puan **4.29** (medyan **5.0**) iken, geç teslim edilen **6.381** siparişte ortalama puan **2.27**'ye (medyan **1.0**) düşmektedir.
  * Gecikme süresi (`delay_days`) ile puan (`review_score`) arasında Pearson **`-0.267`**, Spearman **`-0.176`** bulunmuştur. Siparişlerin yaklaşık %93'ü zamanında geldiği ve bu siparişlerde puan çok az değiştiği için genel ilişki zayıf görünür.
  * İlişki doğrusal değildir. Ortalama puan 10 günden fazla erken gelen siparişlerde **4,32**, 1-5 gün geç kalanlarda **3,14**, 5 günden fazla geç kalanlarda **1,79**'dur.
* **Sonuç ve İş Açısından Yorum:** Geç teslim edilen siparişlerde memnuniyet ortalaması **2.02 puan** daha düşüktür ve bu siparişlerin yaklaşık %62'si 2 veya daha düşük puan almıştır. Siparişi daha da erken ulaştırmak yerine gecikmeleri, özellikle 5 günü aşanları azaltmaya öncelik verilmelidir.
  * **Önemli İstatistiksel Not (Korelasyon ≠ Nedensellik):** Bu korelasyon, **gecikmenin düşük puana tek başına neden olduğunu kanıtlamaz.** Ürün kalitesi, kırık/yanlış ürün gelmesi, satıcı iletişimi veya uzak bölgelerdeki kargo sorunları gibi diğer değişkenler de (karıştırıcı faktörler) puanı düşürmüş olabilir. Bu konu `02-statistics` klasöründe hipotez testleri ve kontrol değişkenli regresyonla (`06_regression.ipynb`) incelenmiştir.

---

## 4. `04_delivery_process.ipynb` — Teslimat Süresi Hangi Aşamada Geçiyor?

* **Projenin Amacı:** Teslimat süresini onay, satıcı ve kargo aşamalarına ayırmak ve geç kalan siparişlerde en çok hangi aşamanın uzadığını bulmak.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`.
* **Yapılan İşlemler:**
  * Her sipariş için üç aşamanın süresi hesaplandı:
    * **Onay:** satın alma → onay.
    * **Satıcı:** onay → kargoya teslim.
    * **Kargo:** kargoya teslim → müşteriye teslim.
  * Eksik tarih veya negatif süre içeren 1.388 kayıt (%1,4) analiz dışında bırakıldı. Bu kayıtların 1.350'sinde sipariş onaylanmadan kargoya verilmiş görünüyordu. Analizde 95.082 sipariş kaldı.
  * Aşamaların ortalama ve medyan süreleri, geç ve zamanında siparişler için ayrı ayrı karşılaştırıldı.
* **Elde Edilen Önemli Bulgular:**

  | Aşama | Ortalama (gün) | Pay | Zamanında (ort.) | Geç (ort.) |
  |---|---|---|---|---|
  | Onay | 0,40 | %3 | 0,39 | 0,50 |
  | Satıcı | 2,85 | %23 | 2,65 | 5,57 |
  | Kargo | 9,36 | %74 | 8,00 | 27,88 |
  | **Toplam** | 12,62 | %100 | 11,05 | 33,95 |

  * Geç ve zamanında siparişler arasındaki 22,9 günlük farkın **%87'si kargo**, %13'ü satıcı aşamasından gelir.
* **Sonuç ve İş Açısından Yorum:** Gecikmeyi azaltmak için öncelik kargo süresi olmalıdır. İkinci adım, siparişi kargoya geç veren satıcıların takibidir. Analiz sürenin nerede uzadığını gösterir, neden uzadığını göstermez.

---

## 5. `05_monthly_delays.ipynb` — Gecikme Oranı Neden Bazı Aylarda Artıyor?

* **Projenin Amacı:** Gecikme oranının Kasım 2017, Şubat 2018 ve Mart 2018'de yükselmesinin nedenini bulmak.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_customers_dataset.csv`.
* **Test Edilen Hipotezler:**
  1. **Yoğunluk:** Bu aylarda sipariş sayısı mı arttı?
  2. **Yavaşlama:** Satıcı veya kargo aşaması mı uzadı?
  3. **Vaat:** Müşteriye daha kısa bir teslimat süresi mi söz verildi?
* **Elde Edilen Önemli Bulgular:**
  * **Yoğunluk kısmen desteklenir.** Kasım 2017'de sipariş sayısı 4.478'den 7.288'e çıkmış, gecikme oranı %4,18'den %12,40'a yükselmiştir. Ancak benzer yoğunluktaki Ocak 2018'de oran yalnızca %5,70'tir.
  * **Yavaşlama desteklenir.** Ortalama kargo süresi Ekim 2017'de 8,41 gündür. Kasım'da 11,09, Şubat 2018'de 13,38, Mart'ta 12,97 güne çıkmıştır.
  * **Vaat desteklenir.** Aralık 2017'de kargo yavaş olduğu hâlde vaat edilen süre 27,68 güne uzatılmış ve gecikme oranı %7,46'ya inmiştir. Mart 2018'de ise kargo hâlâ yavaşken vaat 22,03 güne kısalmış ve gecikme oranı en yüksek değerine, **%18,96**'ya çıkmıştır.
  * Artış beş büyük eyaletin hepsinde görülür, en sert RJ'dedir (Mart 2018'de %34,5).
  * Ağustos 2018'de kargo en hızlı hâlindedir (5,21 gün), ama vaat 15,19 güne indirildiği için gecikme oranı Haziran'dakinden yüksektir.
* **Sonuç ve İş Açısından Yorum:** Gecikme oranı, kargo yavaşladığı hâlde vaat edilen süre buna göre uzatılmadığında yükselir. Vaat edilen süre güncel kargo performansına ve eyalete göre belirlenmelidir.

---

## 6. `06_seller_performance.ipynb` — Satıcı Performansı

* **Projenin Amacı:** Satıcıların ciro, gecikme ve müşteri puanı açısından nasıl ayrıştığını incelemek. Ayrıca satıcı kaynaklı gecikmeyi kargo kaynaklı gecikmeden ayırmak.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_sellers_dataset.csv`.
* **Yapılan İşlemler:**
  * Tek satıcılı 95.195 sipariş ve 2.948 satıcı incelendi. Birden fazla satıcı içeren siparişler (%1,30) sorumlu satıcı ayırt edilemediği için çıkarıldı.
  * **Satıcı geç kargolama** ölçütü tanımlandı: siparişin, satıcının kargoya vermesi gereken son tarihten (`shipping_limit_date`) sonra kargoya verilmesi. Bu ölçüt kargo firmasının süresini içermediği için doğrudan satıcıya atfedilebilir.
  * Oranların birkaç siparişle yanıltıcı olmaması için en az 30 siparişi olan 615 satıcı ayrıca incelendi. Bu satıcılar cironun %76,7'sini oluşturuyor.
  * Satıcı metrikleri arasındaki ilişkiler Spearman korelasyonuyla ölçüldü. Cirosu yüksek ama puanı düşük satıcılar çeyreklik değerlere göre belirlendi.
* **Elde Edilen Önemli Bulgular:**
  * **Ciro az sayıda satıcıda toplanır.** En büyük %10 satıcı cironun %67'sini yapar. Ciro ile puan arasında ilişki yoktur (Spearman −0,09).
  * **Satıcının gecikmesi riski 3,8 kat artırır.** Satıcı geç kargoladığında müşteriye geç teslim oranı %5,4'ten %20,9'a çıkar. Yine de geç siparişlerin **%72,2'sinde satıcı zamanında kargolamıştır**, yani gecikmenin ana kaynağı kargodur.
  * **Müşteri gecikmenin kaynağına bakmaz.** Geç gelen siparişlerin ortalama puanı, satıcı zamanında da kargolamış olsa geç de kargolamış olsa 2,27'dir.
  * **Satıcının gecikmesi, sipariş zamanında gelse bile puanı düşürür:** 4,33'ten 4,08'e.
  * **Çok satan ama düşük puanlı 35 satıcı** cironun %11,7'sini yapıyor. Bu satıcıların 32'sinde zamanında gelen siparişlerin puanı bile platform ortalamasının altındadır. Sorun çoğunlukla teslimat değil, ürün veya hizmet kalitesidir.
  * **Mart 2018'deki artış satıcılardan kaynaklanmamıştır.** Satıcı geç kargolama oranı %8,6 ile önceki aylardan düşüktür. İncelenen satıcıların %85,1'inde müşteriye geç teslim oranı artmıştır, satıcı geç kargolama oranı ise yalnızca %29,2'sinde artmıştır.
* **Sonuç ve İş Açısından Yorum:** Satıcı iyileştirme çalışmaları ciro payı yüksek satıcılardan başlamalıdır. Düşük puanlı büyük satıcılarda müşteri yorumları ve ürün bilgileri incelenmelidir. Mart 2018 gibi sistem geneli artışlarda satıcılara yaptırım uygulamak yanlış hedef olur. Satıcı puanları kargo gecikmelerini de içerdiği için satıcı değerlendirmesinde zamanında gelen siparişlerin puanı gibi daha adil bir ölçüt kullanılabilir.

---

## 7. `07_rfm_segmentation.ipynb` — RFM Segmentasyonu ve Kohort Analizi

* **Projenin Amacı:** Müşterileri yakınlık (Recency), sıklık (Frequency) ve harcama (Monetary) açısından segmentlere ayırmak, müşterilerin geri dönüp dönmediğini ölçmek ve ilk siparişteki gecikmenin geri dönüşü etkileyip etkilemediğini incelemek.
* **Kullanılan Veri Setleri:** `olist_orders_dataset.csv`, `olist_customers_dataset.csv`, `olist_order_payments_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_reviews_dataset.csv`.
* **Yapılan İşlemler:**
  * Müşteri kimliği olarak `customer_unique_id` kullanıldı, çünkü `customer_id` her siparişte yeniden oluşturulur. Teslim edilmiş 96.470 sipariş **93.350 müşteriye** aittir.
  * Aynı gün verilen siparişler tek alışveriş sayıldı. Bu siparişler çoğunlukla tek bir alışverişin birkaç siparişe bölünmesidir.
  * **Sağdan sansürleme** kontrol edildi: Yeni müşterilerin geri dönmek için daha az zamanı olduğundan, tekrar alışveriş oranı sabit izleme pencereleriyle yeniden hesaplandı.
  * RFM bu veriye uyarlandı. R ve M beşe bölündü (quintile), F ise ikili değişken olarak kullanıldı: 1 alışveriş ya da 2 ve üzeri. Müşteriler 6 segmente ayrıldı.
  * Aylık kohort elde tutma oranları ve kümülatif geri dönüş eğrisi hesaplandı.
  * İlk siparişin gecikmesi ve puanı ile 180 gün içinde geri dönüş arasındaki ilişki ki-kare testi ve güç analiziyle incelendi.
* **Elde Edilen Önemli Bulgular:**
  * Müşterilerin **%97,8'i yalnızca bir kez** alışveriş yapmıştır. Tekrar eden müşteriler (%2,2) harcamanın yalnızca %4,2'sini yapar.
  * Ham tekrar alışveriş oranı sansürleme nedeniyle düşük görünür. Her müşteriye eşit süre tanındığında **365 gün içinde geri dönüş oranı %3,3**'tür. Geri dönenlerin ikinci alışverişe kadar geçen medyan süresi 74 gündür, %90'ı 288 gün içinde döner.
  * Neredeyse herkes bir kez alışveriş yaptığı için R skoru aslında müşterinin **ne zaman kazanıldığını** ölçer.
  * Harcamanın yarıdan fazlası iki segmentten gelir: "Yeni – yüksek harcama" (%28,6) ve "Risk altında – yüksek harcama" (%28,0).
  * Aylık elde tutma 1. ayda %0,48, 12. ayda %0,17'dir. Sonraki kohortlar daha az geri dönmektedir: ilk 6 ayda toplam elde tutma Haziran–Eylül 2017 kohortlarında %1,95–2,46, Ekim 2017–Şubat 2018 kohortlarında %1,46–1,73'tür.
  * İlk siparişi geç gelen müşterilerin geri dönüş oranı **%1,59**, zamanında gelenlerin **%2,01**'dir. Göreli olarak %21 daha düşüktür, ama fark istatistiksel olarak anlamlı değildir (p = 0,080). Bu büyüklükte bir farkı tespit etmek için grup başına yaklaşık 15.700 müşteri gerekir, geç grupta 3.846 müşteri vardır. Sonuç kararsızdır.
* **Sonuç ve İş Açısından Yorum:** Olist'in büyümesi neredeyse tamamen yeni müşteri kazanmaya dayanır. Düşük elde tutmanın ana nedeni memnuniyetsizlikten çok iş modeli gibi görünmektedir, çünkü memnun müşteriler de büyük ölçüde geri dönmemektedir. Elde tutma raporlarında ham oran yerine kohort bazlı, sabit pencereli oranlar kullanılmalıdır. Hatırlatma kampanyaları ilk alışverişten yaklaşık 3–4 hafta ve 2,5 ay sonra zamanlanmalı, "Yeni – yüksek harcama" segmentine öncelik verilmelidir.

---

## Nasıl Çalıştırılır?

Kurulum adımları için ana dizindeki [README](../README.md) dosyasına bakın. Notebook'lar `notebooks/` klasöründedir ve numara sırasıyla okunacak şekilde hazırlanmıştır.
