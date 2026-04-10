# BoW-TF-IDF-va-Word2Vec
Markdown
# NLP Text Vectorization & Classification Comparison 🚀

Ushbu loyihada matnli ma'lumotlarni raqamli ko'rinishga keltirish (Text Vectorization) usullari tahlil qilingan va ularning samaradorligi solishtirilgan. 

## 📝 Loyiha haqida
Loyihaning asosiy maqsadi — matnni qayta ishlashda qo'llaniladigan uchta asosiy yondashuvni o'rganish va amalda qo'llash:
1. **Bag of Words (BoW)** - Statistik usul.
2. **TF-IDF** - Vaznli statistik usul.
3. **Word2Vec (Embeddings)** - Semantik (ma'noviy) usul.

Har bir usul yordamida olingan natijalar **Logistic Regression** modeli orqali klassifikatsiya qilingan.

## 🛠 Ishlatilgan texnologiyalar
* **Python** 🐍
* **Gensim** (Word2Vec uchun)
* **Scikit-learn** (BoW, TF-IDF va ML modellar uchun)
* **Matplotlib & PCA** (So'zlarni 2D fazoda vizualizatsiya qilish uchun)
* **Pandas & Numpy** (Ma'lumotlar tahlili uchun)

## 📊 Natijalar
Kichik datasetda olingan natijalar:
| Metod | Accuracy |
| :--- | :--- |
| **BoW** | 1.000 |
| **TF-IDF** | 0.750 |
| **Word2Vec** | 0.625 |

> **Eslatma:** Ma'lumotlar kam bo'lganligi sababli statistik usullar (BoW) yuqori natija ko'rsatgan. Katta hajmdagi matnlar bilan ishlaganda Word2Vec semantikani yaxshiroq tushunadi.

## 🖼 Vizualizatsiya
Loyihada so'zlar orasidagi bog'liqlikni ko'rish uchun **Word2Vec** vektorlari **PCA** yordamida 2 o'lchamli grafikda aks ettirilgan. Bu orqali ma'nosi yaqin so'zlarning fazodagi o'rnini ko'rish mumkin.

## 🚀 Loyihani ishga tushirish
1. Repozitoriyani klonlang:
   ```bash
   git clone [https://github.com/foydalanuvchi_nomi/repo_nomi.git](https://github.com/foydalanuvchi_nomi/repo_nomi.git)
Kerakli kutubxonalarni o'rnating:

Bash
pip install gensim scikit-learn matplotlib pandas numpy
