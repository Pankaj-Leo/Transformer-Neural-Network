# ⚙️ Transformer Neural Network — From Scratch
**An Educational Implementation of the Transformer Architecture with Visual Explanations, Tokenization, and Training Notebook**

> Inspired by [Ajay Halthor's Repository](https://github.com/ajhalthor/Transformer-Neural-Network)  
> Based on *Attention Is All You Need* (Vaswani et al., 2017)

---

## 🧠 Overview
This project provides a **modular, interpretable, and end-to-end implementation of the Transformer Neural Network**, built entirely from scratch using Python and Jupyter Notebooks.

The repository serves both as a **learning resource** and a **technical showcase** of how each Transformer component — tokenization, positional encoding, self-attention, encoder-decoder blocks, and multi-head attention — interact to produce state-of-the-art sequence-to-sequence results.

**Key Features:**
- Step-by-step explanation of each Transformer sub-module.  
- Complete architecture visualization (`Transformer_Architecture_complete.png`).  
- English–Kannada translation dataset included.  
- Ready-to-train model using the final `Transformer_Trainer_Notebook.ipynb`.  
- Emphasis on **clarity, reusability, and interpretability**.

---

## 📁 Repository Structure
```
.
├── dataset/
│   ├── english.txt
│   ├── kannada.txt
│   └── FInal code.ipynb
│
├── Transformer_Architecture_complete.png
├── Transformer_Architecture_complete.drawio
├── Transformer_Trainer_Notebook.ipynb
├── Transformer_Encoder_EXPLAINED!.ipynb
├── Transformer_Decoder_EXPLAINED!.ipynb
├── Self_Attention_for_Transformer_Neural_Networks.ipynb
├── Mutlihead_Attention.ipynb
├── Layer_Normalization.ipynb
├── Sentence_Tokenization.ipynb
├── Positional_Encoding_in_Transformer_neural_networks.ipynb
├── transformer.py
├── LICENSE
└── README.md
```

---

## 🔍 Notebook Modules Overview

| Notebook | Description |
|:--|:--|
| `Sentence_Tokenization.ipynb` | Implements and visualizes tokenization for English–Kannada corpus |
| `Positional_Encoding_in_Transformer_neural_networks.ipynb` | Demonstrates sinusoidal positional encodings |
| `Self_Attention_for_Transformer_Neural_Networks.ipynb` | Explains query-key-value mechanism with examples |
| `Transformer_Encoder_EXPLAINED!.ipynb` | Builds encoder block step-by-step with residuals and normalization |
| `Transformer_Decoder_EXPLAINED!.ipynb` | Implements masked self-attention and cross-attention for decoding |
| `Mutlihead_Attention.ipynb` | Visualizes and implements multi-head attention mechanism |
| `Layer_Normalization.ipynb` | Illustrates normalization dynamics within attention heads |
| `Transformer_Trainer_Notebook.ipynb` | End-to-end training and evaluation pipeline |
| `transformer.py` | Core implementation integrating all modules |

---

## 🧩 Dataset
- Located under `/dataset`  
- Includes **English–Kannada translation corpus** for language modeling.  
- Used for demonstrating **tokenization**, **embedding**, and **sequence learning**.

---

## 🏗️ Architecture Overview
The Transformer model is composed of an **encoder-decoder structure** powered by **multi-head self-attention** and **positional encodings**.

**Diagram Reference:**  
- `Transformer_Architecture_complete.png`  
- `Transformer_Architecture_complete.drawio`

**Core Workflow:**
```
Input → Tokenization → Embedding + Positional Encoding → Encoder Stack
→ Multi-Head Self-Attention → Feedforward → Decoder Stack
→ Masked Attention → Output Projection → Softmax (Predictions)
```

---

## ⚙️ Running the Project

### Option 1: Local Environment
```bash
git clone https://github.com/<your-username>/Transformer-Neural-Network.git
cd Transformer-Neural-Network
pip install -r requirements.txt  # if provided
jupyter notebook
```
Then open `Transformer_Trainer_Notebook.ipynb`.

### Option 2: Google Colab
Upload the notebooks to [Google Colab](https://colab.research.google.com/), ensure the dataset folder is available, and run the cells sequentially.

---

## 📚 Key Learning Outcomes
- Implementation of **Self-Attention** and **Multi-Head Attention**.  
- Detailed breakdown of **Encoder** and **Decoder** layers.  
- Visualization of **Positional Encodings**.  
- Understanding **Layer Normalization**, **Residual Connections**, and **Feedforward Networks**.  
- Reproduction of Transformer architecture from first principles.

---

## 🧠 Tech Stack
| Category | Tools |
|:--|:--|
| **Language** | Python |
| **Libraries** | NumPy, Matplotlib, Torch (optional) |
| **Visualization** | Draw.io, Matplotlib |
| **Environment** | Jupyter Notebook |
| **Dataset** | English–Kannada Text Pairs |

---

## 🏁 References & Acknowledgements
- [Ajay Halthor’s Transformer-Neural-Network Repository](https://github.com/ajhalthor/Transformer-Neural-Network)  
- Vaswani et al. (2017) — *Attention Is All You Need*
- Inspired by the educational architectures from *Jay Alammar’s Illustrated Transformer*   (https://jalammar.github.io/illustrated-transformer/)
- Special thanks to open-source contributors for advancing explainable AI.
