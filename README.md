# Olist E-Ticaret Verisiyle Veri Analizi ve İstatistik

Bu depo, 9 aylık Veri Bilimi ve Yapay Zekâ yol haritamın ilk iki aşamasını içerir: **keşifsel veri analizi** ve **istatistik**. Tüm analizler Kaggle'daki gerçek [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) verisiyle yapılmıştır. Veri, Brezilya'daki yaklaşık 100 bin siparişi (2016–2018) kapsar.

## Ana soru

Notebook'lar tek bir soru etrafında ilerler: **Teslimat gecikmeleri nereden kaynaklanıyor ve müşteriyi nasıl etkiliyor?**

1. **Gecikme ne kadar yaygın ve nerede oluşuyor?** Sürenin hangi aşamada geçtiği, hangi aylarda ve eyaletlerde arttığı, satıcıların payı.
2. **Gecikme müşteri memnuniyetini ne kadar düşürüyor?** Hipotez testleri, güven aralıkları ve kontrol değişkenli regresyon.
3. **Gecikme müşteriyi kaybettiriyor mu?** RFM segmentasyonu ve kohort analiziyle müşterinin geri dönüşü.

## Öne çıkan bulgular

* Teslim edilen siparişlerin **%6,8'i geç** kalıyor. Teslimat süresinin **%74'ü kargo** aşamasında geçiyor. Geç siparişlerdeki ek sürenin de %87'si kargodan geliyor.
* Gecikme oranındaki artışlar, kargo yavaşlarken müşteriye **vaat edilen sürenin kısaltıldığı** aylarda görülüyor. Örneğin Mart 2018'de oran %19'a çıkıyor.
* Satıcının siparişi geç kargolaması riski 3,8 kat artırıyor. Ancak geç siparişlerin %72'sinde satıcı zamanında kargolamış.
* Geç gelen siparişler ortalama **2 puan daha düşük** puan alıyor (5 üzerinden). Bu fark eyalet, fiyat, kargo ücreti ve ürün sayısı kontrol edildiğinde de değişmiyor. Gecikme 6 günü aştığında puan kaybı, 1-5 günlük gecikmedekinin yaklaşık iki katı.
* Müşterilerin **%97,8'i yalnızca bir kez** alışveriş yapıyor. Her müşteriye eşit izleme süresi tanındığında bir yıl içinde geri dönme oranı %3,3. İlk siparişteki gecikmenin geri dönüşü düşürdüğüne dair bir işaret var, ama istatistiksel olarak kanıtlanamıyor.

## Klasörler

| Klasör | İçerik |
|---|---|
| [`01-data-analysis/`](01-data-analysis/README.md) | Veri keşfi, tablo birleştirme, teslimat süreci, aylık gecikmeler, satıcı performansı, RFM ve kohort analizi (7 notebook) |
| [`02-statistics/`](02-statistics/README.md) | Hipotez testleri, ki-kare ve Cramér's V, güven aralıkları, A/B testi, bootstrap, doğrusal ve sıralı lojistik regresyon (6 notebook) |

Her klasörün README dosyasında notebook'ların amacı, yöntemi, bulguları ve sınırlılıkları özetlenmiştir.

## Kullanılan araçlar

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, statsmodels, Jupyter.

## Nasıl çalıştırılır?

1. Depoyu klonlayın ve bir sanal ortam oluşturun (Python 3.15 ile test edilmiştir):
   ```
   python -m venv .venv
   .venv\Scripts\activate          # Windows
   source .venv/bin/activate       # macOS / Linux
   pip install -r requirements.txt
   ```
2. [Kaggle'dan](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) veri setini indirin ve 9 CSV dosyasını `data/raw/olist/` klasörüne koyun. Veri boyutu nedeniyle depoya eklenmemiştir.
3. Notebook'ları Jupyter veya VS Code'da açıp hücreleri sırayla çalıştırın. Notebook'lar veriyi `../../data/raw/olist/` yolundan okur.
