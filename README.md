# 🇮🇩 Indonesian Hate Speech Detection using IndoBERT

[![Python](https://img.shields.io/badge/Python-3.x%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-red)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow)](https://huggingface.co/)
[![Google Colab](https://img.shields.io/badge/Colab-Notebook-orange)](https://colab.research.google.com/)

### 📌 Project Overview
This project aims to detect **Hate Speech** in Indonesian social media comments using **Deep Learning**. We utilize **IndoBERT** (`indobenchmark/indobert-base-p1`), a BERT model pre-trained specifically on the Indonesian language dataset. The model is fine-tuned to classify text into two categories:
1.  **Non-Hate Speech (0)**
2.  **Hate Speech (1)**

This project is part of a Final Year Project (Tugas Akhir) focusing on Natural Language Processing (NLP).

### 📂 Dataset
The dataset used in this project is the **"Indonesian Abusive and Hate Speech Twitter Text"** (Ibrohim & Budi, 2019).
* **Source:** Twitter
* **Total Data:** ~13,000 tweets
* **Features:** The project also utilizes a dictionary of slang words (`new_kamusalay.csv`) to normalize informal Indonesian language (slang/alay) into formal text before processing.

### 🛠️ Methodology
1.  **Data Preprocessing:**
    * Case folding & Cleaning (removing special characters, URLs, user mentions).
    * **Text Normalization:** Converting slang words (e.g., "yg" $\rightarrow$ "yang") using a dictionary.
2.  **Tokenization:** Using `BertTokenizer`.
3.  **Model Fine-Tuning:** Training the IndoBERT model for 3-4 epochs with PyTorch.
4.  **Evaluation:** Measuring performance using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.

### 🚀 How to Run
1.  Clone this repository.
2.  Open the notebook (`.ipynb`) in **Google Colab**.
3.  Upload the required datasets (`data.csv`, `new_kamusalay.csv`) to the Colab runtime.
4.  Run all cells to train the model and test prediction.

### 📊 Results (Example)
* **Accuracy:** ~85-90% (Dependent on training)
* **F1-Score:** High capability in detecting the minority class (Hate Speech).
*(Detailed confusion matrix and charts are available inside the notebook)*

### 📚 References
* **Model:** [IndoBERT by IndoBenchmark](https://huggingface.co/indobenchmark/indobert-base-p1)
* **Dataset:** Ibrohim, M.O., & Budi, I. (2019). Multi-label Hate Speech and Abusive Language Detection in Indonesian Twitter.

---
**Created by Muhammad Arif Rahmat - 2025**
