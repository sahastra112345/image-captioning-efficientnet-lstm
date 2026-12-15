# ✨ Vision-to-Text: Neural Image Captioning

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Flickr8k-success?style=for-the-badge)
![GPU](https://img.shields.io/badge/Trained_On-NVIDIA_T4-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

> **Teaching machines to see and speak.**  
> A multimodal deep learning pipeline that turns raw pixels into natural, human-like sentences using **EfficientNetB0** and **LSTM**.

---

## 🚀 Why This Project?
Humans glance at a photo and instantly understand the story behind it. This project replicates that ability by fusing **Computer Vision** with **Natural Language Processing**:
- 👁️ **The Eyes (`EfficientNetB0`):** Extracts deep visual patterns into a compact 1280-dimensional feature vector.
- 🧠 **The Voice (`LSTM`):** Translates those visual cues into fluent, word-by-word descriptions.

---

## 📊 Performance Scorecard
Tested on unseen images from the **Flickr8k** benchmark:

| Metric | Score | Significance |
| :--- | :---: | :--- |
| 🎯 **BLEU-1** | **`0.5774`** | Strong word-level accuracy |
| 🔗 **BLEU-2** | **`0.4025`** | Natural two-word phrase flow |
| 💡 **METEOR** | **`0.3978`** | Smart synonym & meaning match |
| 📝 **ROUGE-L** | **`0.4488`** | Coherent sentence structure |

---

## 💬 Model in Action
- **🖼️ Input Image:** Street scene (`1685463722_55843b6d3c`)
- **🤖 AI Generated Caption:** *"a man in a black shirt and jeans skateboards down the street"*

---

## 📂 Inside This Repo
- `image_captioning_efficientnet_lstm.ipynb` — Complete code from feature extraction to evaluation
- `tokenizer.pkl` — Trained vocabulary dictionary (7,668 words)
- `README.md` — Project showcase
