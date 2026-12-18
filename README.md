# Yelp Reviews Sentiment Analysis with NLP

[English](#english) | [Türkçe](#türkçe)

---

<a name="english"></a>
## English

Natural Language Processing (NLP) project classifying Yelp user reviews into positive (5-star) and negative (1-star) sentiments using `scikit-learn` pipelines.

### Scope & Stack
- **EDA:** Rating distributions, character lengths, and voting features (`cool`, `useful`)
- **Vectorization:** Comparing Bag-of-Words (`CountVectorizer`) with `TfidfTransformer`
- **Model:** `MultinomialNB` inside an end-to-end `scikit-learn` `Pipeline`
- **Stack:** Python, `pandas`, `numpy`, `scikit-learn`
- **File:** `yelp-reviews-sentiment-analysis.ipynb`

### Dataset Note
The raw `yelp.csv` dataset is excluded from version control via `.gitignore`. Place the file locally in your working directory before re-running the notebook.

---

<a name="türkçe"></a>
## Türkçe

Yelp kullanıcı yorumlarını `scikit-learn` pipeline mimarisi kullanarak pozitif (5 yıldız) ve negatif (1 yıldız) olarak sınıflandıran Doğal Dil İşleme (NLP) çalışmasıdır.

### Kapsam ve Araçlar
- **EDA:** Puan dağılımları, karakter uzunlukları ve oy sütunları (`cool`, `useful`)
- **Vektörleştirme:** `CountVectorizer` ile `TfidfTransformer` karşılaştırması
- **Model:** Uçtan uca `scikit-learn` `Pipeline` içinde `MultinomialNB`
- **Araçlar:** Python, `pandas`, `numpy`, `scikit-learn`
- **Dosya:** `yelp-reviews-sentiment-analysis.ipynb`

### Veri Seti Notu
Ham `yelp.csv` dosyası `.gitignore` ile depo dışında bırakılmıştır. Notebook'u yeniden çalıştırmadan önce dosyayı yerel çalışma klasörünüze ekleyin.
