# Online Retail Sales Analysis 📊

Bu proje, e-ticaret satış verileri üzerinden gerçekleştirilen kapsamlı bir Veri Analizi (Keşifçi Veri Analizi - EDA) çalışmasıdır. Veri temizleme, özellik mühendisliği, zaman serisi analizi ve çok boyutlu özet tablolar (Pivot) gibi temel Veri Bilimi ve İş Zekası (BI) adımlarını içermektedir.

## 🚀 Proje Adımları ve Özellikleri

* **Veri Temizliği (Data Cleaning):** Eksik müşteri ID'lerinin veri kaybı yaşanmadan yönetilmesi ve iptal/iade edilen (negatif miktar) siparişlerin filtrelenmesi.
* **Özellik Üretimi (Feature Engineering):** Satış miktarı ve birim fiyat çarpılarak toplam ciro (`TotalPrice`) metriğinin oluşturulması.
* **Satış Analizi (GroupBy):** Adet ve ciro bazında en çok kazandıran ürünlerin ve en yüksek satış hacmine sahip ülkelerin tespit edilmesi.
* **Zaman Serisi Görselleştirmesi:** Satışların aydan aya değişim trendinin çizgi grafik (Line Chart) ile modellenmesi.
* **Müşteri Segmentasyonu:** Satın alma sıklığı (fatura sayısı) ve toplam harcamaya göre en değerli (VIP) müşterilerin belirlenmesi.
* **Çok Boyutlu Analiz (Pivot Table):** En çok satış yapan ilk 3 ülkenin aylık ciro değişimlerinin matris formatında çapraz analizi.

## 🛠️ Kullanılan Teknolojiler

* **Dil:** Python
* **Kütüphaneler:** `pandas`, `matplotlib`, `seaborn`
* **Veri Seti:** [Kaggle Online Retail Dataset](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset)

## 💻 Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için gerekli kütüphaneleri aşağıdaki komutla yükleyebilirsiniz:

```bash
pip install pandas matplotlib seaborn
