# 01 - Data Analysis: Olist E-Commerce Veri Analizi

Bu klasör, 9 aylık Veri Bilimi ve Yapay Zekâ yol haritasının ilk aşaması olan **Keşifsel Veri Analizi (EDA)** çalışmalarını içerir. Tüm analizler Kaggle üzerindeki gerçek **Brazilian E-Commerce Public Dataset by Olist** veri seti üzerinde gerçekleştirilmiştir.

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
  * Geç (`is_late == True`) ve zamanında/erken (`is_late == False`) teslim edilen siparişlerin ortalama ve medyan puanları karşılaştırıldı, Pearson korelasyon katsayısı hesaplandı.
* **Elde Edilen Önemli Bulgular:**
  * Zamanında/erken teslim edilen **89.443** siparişte ortalama puan **4.29** (medyan **5.0**) iken, geç teslim edilen **6.381** siparişte ortalama puan **2.27**'ye (medyan **1.0**) düşmektedir.
  * Gecikme süresi (`delay_days`) ile puan (`review_score`) arasında **`-0.267`** değerinde negatif yönlü bir korelasyon bulunmuştur.
* **Sonuç ve İş Açısından Yorum:** Geç teslim edilen siparişlerde memnuniyet ortalaması **2.02 puan** daha düşüktür ve bu siparişlerin yaklaşık %62'si 2 veya daha düşük puan almıştır.
  * **Önemli İstatistiksel Not (Korelasyon ≠ Nedensellik):** Bulunan `-0.267` değerindeki negatif korelasyon, **gecikmenin düşük puana tek başına neden olduğunu kanıtlamaz.** Ürün kalitesi, kırık/yanlış ürün gelmesi, satıcı iletişimi veya uzak bölgelerdeki kargo sorunları gibi diğer değişkenler de (karıştırıcı faktörler) puanı düşürmüş olabilir. İstatistiksel nedensellik için bir sonraki aşama olan `02-statistics` modülünde hipotez testleri ve çok değişkenli analizler uygulanacaktır.