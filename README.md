# Hindi Fake News Detection 🇮🇳📰

A robust system for detecting fake news in Hindi (a low-resource language) combining **18 handcrafted linguistic features** with machine learning models and a **BiLSTM** deep learning architecture.

## 📊 Overview

* **Objective:** Classify Hindi news articles as `Fake` or `Legit`.
* **Dataset:** Sourced from **De et al.** (IIT Hyderabad/Patna), utilizing the "Transformer-Based Approach to Multilingual Fake News Detection" dataset.
* **Methodology:** Comparative analysis between traditional ML (SVM, Random Forest) using handcrafted features vs. Deep Learning (BiLSTM) using raw text.

## 🛠️ Feature Extraction

We implemented **18 handcrafted linguistic features** to capture lexical and stylistic patterns:
* **Structural:** Word/Character count, Avg word length, Sentence stats.
* **Stylistic:** Punctuation density (`!`, `?`, `।`), Whitespace usage.
* **Semantic:** Stopword ratio, Unique vocabulary, Clickbait words.
* **Specifics:** Pronoun usage (1st/2nd person), English character ratio, Digit usage.

## 📈 Experimental Results

All models were evaluated on the same test set. **Random Forest** outperformed BiLSTM, proving the effectiveness of handcrafted features in low-resource scenarios.

| Model | Accuracy | F1-Score (Macro) | Key Observation |
| :--- | :---: | :---: | :--- |
| **SVM** | 65.28% | 0.65 | Balanced but moderate performance. |
| **Random Forest** | **82.90%** | **0.83** | **Best Model.** Excellent discrimination using ensemble learning. |
| **BiLSTM** | 65.28% | **0.64** | Limited by dataset size and lack of pre-trained embeddings. |

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/hindi-fake-news-detection.git](https://github.com/your-username/hindi-fake-news-detection.git)
    cd hindi-fake-news-detection
    ```

2.  **Install dependencies:**
    ```bash
    pip install numpy pandas scikit-learn matplotlib tqdm tensorflow
    ```

3.  **Update Dataset Paths:**
    Ensure the `Train` and `Test` folder paths in `main.py` point to your local data location.

4.  **Run the script:**
    ```bash
    python main.py
    ```

## 📚 Reference

If you use this methodology or dataset, please cite the original paper:
> **Arkadipta De, Dibyanayan Bandyopadhyay, Baban Gain, Asif Ekbal.**
> *A Transformer-Based Approach to Multilingual Fake News Detection in Low-Resource Languages.*

## 👨‍💻 Author

**Sumit Sharma**
*Computer Science & Engineering*
(NLP | Machine Learning | Deep Learning)
