<h1 align="center">Hi, I'm Reyal Akhundov </h1>
<h3 align="center">Data Analytics Specialist @ Baku Metro · Computer Science student @ AzTU</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/reyalakhundov/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:akhundovreyal@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.kaggle.com/reyalaxundov42"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
  <a href="https://huggingface.co/Reyal"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
</p>

---

## 🚇 About me

I build AI and data solutions for public transport at **Baku Metro**, where I've been working since 2025.
My work goes from raw data to a working product: training models, deploying them as internal tools,
managing databases and designing process flows for business cases.

I'm currently finishing my **BSc in Computer Science at Azerbaijan Technical University (2023–2027)**
and preparing to pursue an **MSc in Artificial Intelligence**.

## 🔬 Research interests

- 📈 **Time-series forecasting:** passenger demand and flow prediction
- 🧠 **Efficient / small LLMs:** getting strong results on limited hardware
- 📚 **Retrieval-Augmented Generation (RAG):** search and Q&A over documents
- 🚆 **AI for transportation:** smarter, data-driven urban mobility
- 👁️ **Computer vision:** detection and counting from video streams

## 🛠️ What I work on

- Deploying AI/ML models as usable products for internal teams
- Building web applications and dashboards
- Database administration and data pipelines
- Business process modeling and analysis

## 🧰 Tech stack

**Languages:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**ML / AI:** ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)

**Data:** ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

**Tools:** ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
## 📌 Featured project

### 🚇 [Day-Ahead Metro Ridership Forecasting](https://github.com/AxundovReyal/metro-ridership-forecasting)

A reproducible benchmark of 7 forecasting models for hourly passenger demand at the 20 busiest
New York City Subway stations, using open MTA data, weather and public holidays.

- Compares statistical baselines, **LightGBM**, a global **LSTM** (PyTorch) and the **Chronos-Bolt** foundation model
- Leakage-safe day-ahead evaluation with MAE, RMSE, WAPE, MASE and peak-hour error
- **Key finding:** zero-shot Chronos-Bolt, never trained on this data, was the most accurate model
  (WAPE 12.6%, about 28% lower MAE than the weekly baseline) and outperformed the trained models
- Interactive Streamlit dashboard, automated tests and CI

`Python` · `PyTorch` · `LightGBM` · `Chronos` · `pandas` · `Streamlit`

### 🍅 [Tomato Leaf Disease Detection and Similarity Search](https://github.com/AxundovReyal/Comprehensive-Tomato-Disease-Detection-and-Similarity-Search-using-Deep-Learning)

A deep learning system that classifies tomato leaf diseases from images and retrieves visually
similar cases, built on 10 classes of the PlantVillage dataset.

- Benchmarked 6 architectures: baseline CNN, AlexNet, Inception v3, DeepLabV3, U-Net++ and Recurrent U-Net
- Best model (AlexNet) reached **98.7% validation accuracy** and **0.986 F1**
- FAISS-based similarity search returns the most similar known cases for a new leaf image
- Vision component of **Explainable Agro AI**, submitted to the **Gemma 4 Good Hackathon (Google DeepMind × Kaggle)**, where a LoRA fine-tuned Gemma model adds multilingual guidance for farmers

`Python` · `TensorFlow/Keras` · `PyTorch` · `FAISS` · `Computer Vision`

### 🇦🇿 [AzRAG-Bench: Retrieval-Augmented QA in Azerbaijani](https://github.com/AxundovReyal/azerbaijani-rag-benchmark)

The first open, human-verified benchmark for Retrieval-Augmented Generation in Azerbaijani,
built from Azerbaijani Wikipedia, and a systematic study of retrievers and small LLMs on it.

- Compares 8 retrievers: BM25 (with Azerbaijani-aware normalisation and light stemming), LaBSE, multilingual-E5, BGE-M3 and a hybrid
- Evaluates 6 small open LLMs (0.5–3B: Qwen2.5, Llama 3.2, Gemma 2) in closed-book, RAG and oracle-context settings to separate knowledge, retrieval and reading errors
- Questions drafted by an LLM and reviewed by hand; runs end-to-end on a free Colab GPU
- **Key finding:** small LLMs answer almost no Azerbaijani questions without retrieval (≤5%), but with a hybrid retriever 2–3B models reach 82–83% accuracy, while models under 2B are confused by retrieved context

`Python` · `Transformers` · `Sentence-Transformers` · `RAG` · `LLM evaluation` · `NLP`

## 🌱 Currently

- 🎓 Preparing applications for an MSc in Artificial Intelligence
- 🔭 Working on AI products for Baku Metro
- 💬 Open to research collaborations in forecasting, LLMs and AI for transport

<p align="center"><i>📍 Baku, Azerbaijan</i></p>
