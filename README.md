# Image Captioning using EfficientNetB0 & LSTM

An end-to-end multimodal deep learning model (M-RNN architecture) trained on the **Flickr8k** dataset to generate descriptive captions for images.

## Architecture
- **Visual Encoder:** Pre-trained `EfficientNetB0` (ImageNet weights, global average pooling → 1280-dim feature vector)
- **Language Decoder:** Embedding layer (256-dim) + `LSTM` (256 units) merged with visual features to predict word sequences

## Evaluation Results (Flickr8k Test Set)
| Metric | Score |
| :--- | :--- |
| **BLEU-1** | 0.5774 |
| **BLEU-2** | 0.4025 |
| **METEOR** | 0.3978 |
| **ROUGE-L** | 0.4488 |

## Tech Stack
Python, TensorFlow / Keras, EfficientNetB0, NLTK, Rouge-Score, NumPy, Pandas
