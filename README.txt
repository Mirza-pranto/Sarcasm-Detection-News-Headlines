# 🎭 Sarcasm Detection in News Headlines 

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)](https://www.tensorflow.org/)
[![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow)]()

## 📌 Project Overview
[cite_start]Sarcasm is notoriously difficult for Natural Language Processing (NLP) systems to detect due to the lack of conversational context and tonal cues[cite: 17, 18]. 

This project tackles automated sarcasm identification in short-text news headlines. [cite_start]We utilized a benchmark dataset of **26,709 headlines** from *The Onion* (sarcastic) and *HuffPost* (non-sarcastic)[cite: 19]. [cite_start]Through a three-tier modeling approach, we evaluated the performance differences between traditional Machine Learning, sequence-based Deep Learning, and state-of-the-art Transformer models[cite: 19, 32].

📄 **[Read the full research report here](./docs/cse437%20(3).pdf)**

## 🧠 Architectures Evaluated
[cite_start]Our codebase strategically shifts through increasing levels of model complexity to quantify the value of sequence memory and multi-head attention[cite: 32, 33]:

1. [cite_start]**Baseline Machine Learning:** Random Forest and Support Vector Machines (SVM) using high-dimensional TF-IDF vector spaces[cite: 53, 57, 58].
2. [cite_start]**Deep Learning:** A Bidirectional Long Short-Term Memory (Bi-LSTM) network to capture sequential nature and linguistic incongruities[cite: 21, 59].
3. [cite_start]**Transformers:** A fine-tuned `bert-base-uncased` model utilizing the HuggingFace framework for deep contextual understanding[cite: 61].

## 📊 Key Results
[cite_start]While traditional machine learning algorithms successfully recognized superficial text properties, transformer-based architectures proved essential for recognizing the deep pragmatic inconsistencies inherent to sarcasm[cite: 23].

| Model | Accuracy | F1-Score |
| :--- | :--- | :--- |
| Random Forest | 76.71% | 0.7223 |
| SVM (Linear) | 78.40% | 0.7441 |
| Bi-LSTM | 79.13% | 0.7572 |
| **BERT (PyTorch)** | **84.87%** 🏆 | **0.8248** |

[cite_start]*Note: BERT significantly outperformed all other models, proving that multi-head attention mechanisms are highly suited for identifying the contrasting word alignments found in satirical text[cite: 94, 174, 175].*

## 💻 Installation and Usage

1. Clone the repository:
   ```bash
   git clone [https://github.com/YourUsername/Sarcasm-Detection-News-Headlines.git](https://github.com/YourUsername/Sarcasm-Detection-News-Headlines.git)
   cd Sarcasm-Detection-News-Headlines