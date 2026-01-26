# 🔍 Vibe-Miner: Cross-Domain Sentiment Analysis

An end-to-end Machine Learning project that explores the portability of sentiment analysis models between different domains: **Cinema (IMDB)** and **E-commerce (Amazon)**.

## 📌 Project Overview
The goal of this project is to determine how well a model trained on one type of text (movie reviews) can generalize to a completely different type of text (product reviews). This demonstrates the **Domain Shift** challenge in Natural Language Processing (NLP).

## 🧪 Experiment Phases

### Phase 1: In-depth IMDB Analysis (Baseline)
Before the cross-domain tests, a deep-dive analysis was performed on the IMDB dataset. 
* **Focus:** Understanding feature contributions and model transparency.
* **Technique:** Implementation of an "Explanation Function" to visualize how specific words (e.g., "surprisingly good", "great acting") contribute to the final probability.
* **Result:** Established a solid baseline with high confidence scores for movie-specific vocabulary.

### Phase 2: Cross-Domain & Native Testing
We then expanded the experiment to include Amazon product reviews to test the model's adaptability.

| Scenario | Training Data | Testing Data | Accuracy |
| :--- | :--- | :--- | :--- |
| **1. Baseline** | IMDB | IMDB | **88.75%** |
| **2. Cross-Domain** | IMDB | Amazon | **79.67%** |
| **3. Native Domain** | Amazon | Amazon | **90.63%** |

## 💡 Key Insights
* **The Transfer Gap:** There is a **~9% drop** in accuracy when the IMDB model is tested on Amazon. This happens because the model looks for movie-specific terms (like *acting, script, plot*) which are absent in product reviews.
* **Universal Sentiment:** Despite the drop, a **79.67% accuracy** in a "Zero-shot" transfer is impressive. It proves that core emotional indicators (e.g., *amazing, worst, waste*) are universal.
* **Domain Optimization:** Training specifically on Amazon data yielded the highest performance (**90.63%**), as the model learned to recognize shopping-specific signals like *shipping* and *build quality*.

## 📊 Visualizations
### Confusion Matrices
The following plots show the performance difference between the Internal Test (IMDB) and the Cross-Domain Test (Amazon).
![Confusion Matrices](data/processed/confusion_matrices.png)

### Feature Importance
These are the top words the model uses to decide if a review is Positive or Negative.
![Top Features](data/processed/top_features.png)

## 🛠️ Tech Stack
* **Python 3.14 / Anaconda**
* **Scikit-Learn** (Logistic Regression, TF-IDF)
* **Pandas, NumPy, OpenPyXL**
* **Matplotlib & Seaborn**
* **Joblib** (Model Serialization)

## 📂 Project Structure
* `data/raw/`: Original CSV datasets.
* `data/processed/`: Cleaned data and exported plots.
* `models/`: Saved `.pkl` files for the trained models and vectorizer.
* `notebooks/`: The main Jupyter Notebooks including the initial IMDB deep-dive.