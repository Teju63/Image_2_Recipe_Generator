# 🍕 Multimodal Recipe Generator
### Image → Ingredients → Recipe + Nutrition + Healthy Alternatives
## 📌 Overview

A **Deep Learning + Generative AI** powered web application that:
- 📸 Takes a **food image** as input
- 🔍 **Detects the dish** using a fine-tuned ResNet50 model
- 🥘 **Extracts ingredients** using Groq Vision (LLaMA 4)
- 📊 **Estimates nutrition** (calories, protein, carbs, fat, fiber) via USDA API
- 👨‍🍳 **Generates full recipe** step-by-step using Groq LLaMA
- 🥗 **Suggests healthy alternatives** using Gen-AI

> **100% Free APIs — No paid services required!**

## 🏗️ Project Architecture
```
┌─────────────────────────────────────────────────────┐
│                   GRADIO WEB UI                     │
│         (Upload / Webcam / Clipboard)               │
└──────────────────────┬──────────────────────────────┘
                       │ Food Image
          ┌────────────▼────────────┐
          │   ResNet50 (Fine-tuned) │  ← Food-101 Dataset
          │   Food Classification  │     101 Categories
          └────────────┬────────────┘
                       │ Dish Name
          ┌────────────▼────────────┐
          │  Groq Vision (LLaMA 4) │  ← Image + Prompt
          │  Ingredient Extraction │
          └─────┬──────────┬───────┘
                │           │
   ┌────────────▼──┐   ┌────▼──────────────┐
   │  USDA FoodData│   │  Groq LLaMA 3.1   │
   │  Nutrition API│   │  Recipe Generator  │
   └────────────┬──┘   └────┬──────────────┘
                │            │
          ┌─────▼────────────▼──────┐
          │     Final Output        │
          │  Nutrition + Recipe +   │
          │  Healthy Alternatives   │
          └─────────────────────────┘


## 🛠️ Tech Stack

| Component | Technology | Cost |
|-----------|-----------|------|
| Food Classification | ResNet50 + Transfer Learning | ✅ Free |
| Dataset | Food-101 (101,000 images) | ✅ Free |
| Vision + Ingredient Extraction | Groq LLaMA 4 Scout | ✅ Free |
| Recipe Generation | Groq LLaMA 3.1 8B Instant | ✅ Free |
| Nutrition Data | USDA FoodData Central API | ✅ Free |
| Web UI | Gradio | ✅ Free |
| Training Environment | Google Colab (T4 GPU) | ✅ Free |


## 📁 Project Structure
Recipe/
│
├── Recipe.ipynb              # Main Colab notebook
├── food_model.pth            # Saved ResNet50 model weights
├── best_food_model.pth       # Best accuracy checkpoint
├── data/
│   └── food-101/             # Food-101 dataset (auto-downloaded)
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Open in Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Teju63/FeedBack_2/blob/main/Recipe.ipynb)

### 2. Enable GPU
```
Runtime → Change runtime type → T4 GPU → Save
```

### 3. Install Dependencies
```python
!pip install torch torchvision groq gradio requests pillow
```

### 4. Get Free API Keys

| API | Link | Free Tier |
|-----|------|-----------|
| Groq | [console.groq.com](https://console.groq.com) | 14,400 req/day |
| USDA FoodData | [fdc.nal.usda.gov](https://fdc.nal.usda.gov/api-guide) | Unlimited |

### 5. Add API Keys in Notebook
```python
GROQ_API_KEY = "your_groq_api_key_here"
USDA_API_KEY = "your_usda_api_key_here"
```

---

## 📊 Model Performance

| Configuration | Accuracy |
|--------------|----------|
| Baseline (5 epochs, frozen) | ~57% |
| + Unfreeze layer3/layer4 | ~72% |
| + Data Augmentation | ~78% |
| + LR Scheduler (15 epochs) | **~82-85%** |

---

## 📤 Sample Output
```
🍽️  Detected Dish  : Margherita Pizza
🥘  Ingredients    : pizza dough, tomato sauce, mozzarella, basil, olive oil

📊  Nutrition Table (per 100g):
    Ingredient           Cal    Prot   Carbs   Fat   Fiber
    -------------------------------------------------------
    pizza dough         266.0    8.0    54.0   2.1    2.0
    tomato sauce         29.0    1.5     5.8   0.4    1.2
    mozzarella cheese   280.0   22.0     2.2  17.0    0.0
    basil                23.0    3.2     2.7   0.6    1.6
    olive oil           884.0    0.0     0.0 100.0    0.0
    -------------------------------------------------------
    TOTAL              1482.0   34.7    64.7 120.1    4.8

👨‍🍳  Recipe        : Step-by-step instructions by LLaMA AI
🥗  Healthy Tips   : AI-suggested ingredient swaps
```

---

## 🔮 Future Improvements
- [ ] Deploy permanently on Hugging Face Spaces
- [ ] Add portion size estimation
- [ ] Support multiple dishes in one image
- [ ] Add meal planning feature

---

## 👩‍💻 Author
**Teju63** — [@Teju63](https://github.com/Teju63)

---

## 🙏 Acknowledgements
- [Food-101 Dataset](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/) — ETH Zurich
- [Groq](https://groq.com) — Free LLaMA API
- [USDA FoodData Central](https://fdc.nal.usda.gov/) — Free Nutrition API
- [PyTorch](https://pytorch.org) | [Gradio](https://gradio.app)

---
<p align="center">Built with ❤️ using Deep Learning + Gen-AI | 100% Free Stack</p>

<img width="1384" height="656" alt="Screenshot 2026-03-02 233245" src="https://github.com/user-attachments/assets/00af86b2-9bcb-40fc-ad9a-a60637d65897" />
<img width="1305" height="634" alt="Screenshot 2026-03-02 233256" src="https://github.com/user-attachments/assets/fc4b19a1-6da3-4461-9f05-046e332622c5" />


