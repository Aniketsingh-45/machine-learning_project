<div align="center">

# 🤖 Machine Learning & AI Projects Portfolio

**Five practical, end-to-end Machine Learning, NLP, Generative AI, and Data Analytics web apps — built with Python and deployed live so anyone can try them right in the browser.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Live%20Apps-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML%20Models-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Gemini AI](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Aniketsingh-45/machine-learning_project)

[Live Apps](#-live-apps-at-a-glance) · [Projects in Detail](#-projects-in-detail) · [Tech Stack](#-technology-stack) · [Folder Structure](#-repository-structure) · [Run Locally](#-how-to-run-locally)

</div>

---

## 👋 Welcome! What Is This Repository?

This repository brings together **five complete Machine Learning and AI web applications** covering healthcare prediction, smart agriculture, movie and music discovery, and everyday chat analytics.

Whether you are a **non-technical visitor** wanting to test the apps immediately, a **recruiter** reviewing end-to-end work, or a **developer** exploring how the models and UIs are built, every project below includes:
- A **live website link** you can open in one click (no setup required)
- Plain-English explanations of **what it does** and **how it works**
- Direct links to the **documentation, source code, datasets, and training notebooks**

---

## 🚀 Live Apps at a Glance

Click any **Open Live App** link below to try the deployed application right away:

| Project | What It Does (In Simple Terms) | Core AI / ML Approach | Live Website | Docs & Code |
| :--- | :--- | :--- | :--- | :--- |
| **🌍 [Life Expectancy Predictor](life-expectancy/README.md)** | Estimates a country's average life expectancy from 19 health, education, and economic indicators. | Random Forest Regressor (`scikit-learn`) | [🌐 Open Live App](https://life-expectancy-2.streamlit.app/) | [README](life-expectancy/README.md) · [App](life-expectancy/app.py) |
| **🌾 [Fasal Saakshi](fasal-saakshi/README.md)** | Diagnoses crop health from a photo, checks local weather, gives bilingual farming advice, and builds insurance-ready PDF reports. | Google Gemini Vision + Rule Engine + Open-Meteo | [🌐 Open Live App](https://fasal-saakshi-crop-health-1.streamlit.app/) | [README](fasal-saakshi/README.md) · [App](fasal-saakshi/app.py) · [Deploy Guide](fasal-saakshi/DEPLOYMENT_GUIDE.md) |
| **🎬 [CineMatch](movie-recommending-system/README.md)** | Finds movies similar to your favorites using plots, genres, cast, and directors, complete with live posters and match scores. | NLP Bag-of-Words (`CountVectorizer`) + Cosine Similarity | [🌐 Open Live App](https://movie-recommanding-system-1.streamlit.app/) | [README](movie-recommending-system/README.md) · [App](movie-recommending-system/app.py) |
| **🎵 [VibeSync](song-recommending-system/README.md)** | Recommends Indian songs (Hindi, Tamil, Punjabi, Telugu) with a similar musical vibe, album cover art, and 30-second previews. | Acoustic Feature Scaling + Cosine Similarity (FastAPI + Streamlit) | [🌐 Open Live App](https://vibe-sync-pro.streamlit.app/) | [README](song-recommending-system/README.md) · [UI](song-recommending-system/app.py) · [API](https://song-recommanding-system.onrender.com) |
| **💬 [ChatScape](whatsapp-chat-analysis/README.md)** | Turns exported WhatsApp `.txt` chats into visual insights: peak hours, top words & emojis, shared links, and politeness stats. | Regex Log Parser + Pandas Analytics | [🌐 Open Live App](https://chatscape-chat-analyser.streamlit.app/) | [README](whatsapp-chat-analysis/README.md) · [App](whatsapp-chat-analysis/app.py) |

---

## 🔍 Projects in Detail

### 1. 🌍 Life Expectancy Predictor

> **Predict how health, schooling, and economic indicators shape national life expectancy.**

- **🔗 Links:** [🌐 Live Website](https://life-expectancy-2.streamlit.app/) · [📖 Project README](life-expectancy/README.md) · [💻 App Code](life-expectancy/app.py) · [📓 Random Forest Notebook](life-expectancy/train_with_RF%20%281%29.ipynb) · [📓 XGBoost Notebook](life-expectancy/Doing_XGboost.ipynb) · [🐳 DockerFile](life-expectancy/DockerFile)

**What you can do:**
- Pick an illustrative baseline scenario from the sidebar or customize **19 indicators** across four tabs (*Country & Economy*, *Health & Immunization*, *Demographics & Mortality*, and *Lifestyle & Education*).
- Generate an instant life-expectancy prediction with a clean **Plotly** gauge chart.
- Inspect the full input summary and export your inputs plus prediction as a `.csv` file.

**How it works under the hood:**
- Trained on historical **World Health Organization (WHO)** data (`2,350` training rows / `588` test rows) comparing Random Forest and XGBoost experiments.
- The deployed **Random Forest Regressor** achieves **$R^2 \approx 0.9669$** and **$\text{MAE} \approx 1.11$ years**, with *Schooling*, *Income composition of resources*, *HIV/AIDS*, and *Adult Mortality* among the strongest predictors.

---

### 2. 🌾 Fasal Saakshi — AI Crop Advisory

> **AI-powered crop health check, localised weather intelligence, and loss-evidence PDF generator for small farmers.**

- **🔗 Links:** [🌐 Live Website](https://fasal-saakshi-crop-health-1.streamlit.app/) · [📖 Project README](fasal-saakshi/README.md) · [💻 App Code](fasal-saakshi/app.py) · [🚀 Deployment Guide](fasal-saakshi/DEPLOYMENT_GUIDE.md)

**What you can do:**
- Upload a crop photo for a plain-language condition read, severity assessment, and recommended next steps (works with a **Gemini API key** or out-of-the-box in `[DEMO MODE]`).
- Fetch **live 7-day rainfall and current temperature** for your plot location via Open-Meteo (no API key required).
- View an explainable **English or Hindi** advisory covering irrigation, pest watch, and regenerative farming practices.
- Generate a downloadable **PDF loss-evidence packet** (via ReportLab) combining photo, weather, and vegetation trend signals to help support crop insurance claims.

**How it works under the hood:**
- **AI reads, code decides:** Google Gemini (`google-genai`) interprets crop photos and text, while deterministic thresholds in [`advisory.py`](fasal-saakshi/advisory.py) keep recommendations consistent and explainable.
- Built for *Build with AI: Code for Communities, Second Edition (Track 4)*; includes a clean swap-in interface in [`satellite.py`](fasal-saakshi/satellite.py) (currently simulated NDVI placeholder data, ready for Google Earth Engine).

---

### 3. 🎬 CineMatch — AI Movie Recommender System

> **Discover your next watch based on story DNA, cast, genres, and directorial style.**

- **🔗 Links:** [🌐 Live Website](https://movie-recommanding-system-1.streamlit.app/) · [📖 Project README](movie-recommending-system/README.md) · [💻 App Code](movie-recommending-system/app.py) · [📓 Training Notebook](movie-recommending-system/movie_recomader_system.ipynb) · [📦 Standalone Repo](https://github.com/Aniketsingh-45/movie_recommanding_system)

**What you can do:**
- Search across **4,806 indexed movies** or hit **Surprise Me** for instant discovery.
- Preview the selected movie's spotlight card, then browse `4` to `10` tailored recommendations with live posters, IMDb ratings, directors, release years, and plot synopses.
- Sort by strongest match or highest rating and inspect match percentages in an interactive **Altair** bar chart.

**How it works under the hood:**
- Built on the **TMDB 5000 Movies & Credits** dataset, merging `overview`, `genres`, `keywords`, top 3 `cast`, and `director` into normalized tags using **NLTK's `PorterStemmer`**.
- Converts tags into a `5,000`-dimensional Bag-of-Words vector space (`CountVectorizer`) and scores similarity via **Cosine Similarity**, paired with live **OMDb & TMDb API** poster/metadata retrieval.

---

### 4. 🎵 VibeSync — Smart Indian Music Recommendation System

> **Find Indian tracks that share the same acoustic mood, rhythm, and energy — with instant 30-second previews.**

- **🔗 Links:** [🌐 Live Website](https://vibe-sync-pro.streamlit.app/) · [⚡ Live FastAPI Backend](https://song-recommanding-system.onrender.com) · [📖 Project README](song-recommending-system/README.md) · [🎨 Frontend Code](song-recommending-system/app.py) · [⚙️ Backend API Code](song-recommending-system/main.py) · [📓 Training Notebook](song-recommending-system/csv/song_recommanding.ipynb)

**What you can do:**
- Search freely across **13,400+ Indian songs** — case-insensitive, variant-aware, and typo-tolerant (even if you misspell a title).
- Filter recommendations by **All Languages**, **Hindi**, **Tamil**, **Punjabi**, or **Same as Matched Song** (also detects **Telugu** tracks).
- View HD `600x600` album artwork, listen to **30-second in-app audio previews**, explore similar vibes from any result, and save session favorites.

**How it works under the hood:**
- Uses a decoupled **FastAPI** backend (`main.py`, deployed on Render) and **Streamlit** frontend (`app.py`, deployed on Streamlit Cloud).
- Computes **Cosine Similarity** over Min-Max scaled Spotify acoustic features (`danceability`, `energy`, `acousticness`, `tempo`, `valence`), filters out duplicate remixes/variants, and enriches results concurrently using the **Apple iTunes Search API**.

---

### 5. 💬 ChatScape — WhatsApp Chat Analyzer

> **Turn raw WhatsApp `.txt` exports into clear, interactive conversation analytics.**

- **🔗 Links:** [🌐 Live Website](https://chatscape-chat-analyser.streamlit.app/) · [📖 Project README](whatsapp-chat-analysis/README.md) · [💻 App Code](whatsapp-chat-analysis/app.py) · [🧹 Parser](whatsapp-chat-analysis/preprocessor.py) · [📊 Analytics Engine](whatsapp-chat-analysis/helper.py)

**What you can do:**
- Export any personal or group WhatsApp chat (*Without Media* `.txt`), upload it, and explore overall or per-person statistics across any custom date range.
- Read an auto-generated **executive summary** alongside a **Politeness & Vibe Tracker** (apologies, thank-yous, laughter, affection, and questions).
- Explore monthly/daily timelines, **24-hour Night Owl vs. Early Bird cycles**, member leaderboards, top **English & Hinglish** stopword-filtered words and emojis, a clickable **Shared Links Hub**, and an interactive **Keyword Explorer**.
- Filter and download formatted conversation logs as `.txt` or `.csv` (*note: run locally for private chats*).

**How it works under the hood:**
- [`preprocessor.py`](whatsapp-chat-analysis/preprocessor.py) parses multi-format WhatsApp timestamped logs with regular expressions into a clean **Pandas** DataFrame, and [`helper.py`](whatsapp-chat-analysis/helper.py) computes timelines, NLP word frequencies, domain breakdowns, and vibe metrics rendered in **Streamlit** & **Altair**.

---

## 🔧 Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Web UI & Visualization** | [Streamlit](https://streamlit.io/), [Plotly](https://plotly.com/python/), [Altair](https://altair-viz.github.io/) |
| **Machine Learning & NLP** | [scikit-learn](https://scikit-learn.org/) (Random Forest, CountVectorizer, Cosine Similarity), XGBoost (experimentation), [NLTK](https://www.nltk.org/), `difflib` |
| **Data & Backend APIs** | [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/), [FastAPI](https://fastapi.tiangolo.com/), [Uvicorn](https://www.uvicorn.org/), `joblib` / `pickle` |
| **Generative AI & External APIs** | [Google Gemini (`google-genai`)](https://ai.google.dev/), [Open-Meteo API](https://open-meteo.com/), [OMDb](https://www.omdbapi.com/) & [TMDb](https://www.themoviedb.org/), Apple iTunes Search API, [ReportLab](https://www.reportlab.com/) |
| **Deployment & Containers** | [Streamlit Community Cloud](https://share.streamlit.io/), [Render](https://render.com/), [Docker](https://www.docker.com/) |

---

## 📂 Repository Structure

```text
machine-learning_project/
├── README.md                          # Main portfolio overview & directory (this file)
│
├── life-expectancy/                   # 🌍 Life Expectancy Predictor
│   ├── app.py                         # Streamlit dashboard & Plotly gauge
│   ├── life-expectancy-model.pkl      # Pre-trained Random Forest model
│   ├── train_with_RF (1).ipynb        # EDA & Random Forest training notebook
│   ├── Doing_XGboost.ipynb            # XGBoost comparison experiments
│   ├── Life Expectancy Data.csv       # Raw WHO / Kaggle dataset
│   ├── life_expectancy_clean.csv      # Cleaned dataset
│   ├── DockerFile                     # Container build definition
│   ├── requirements.txt               # Pinned dependencies
│   └── README.md                      # Detailed project documentation
│
├── fasal-saakshi/                     # 🌾 Fasal Saakshi AI Crop Advisory
│   ├── app.py                         # Streamlit multi-tab farmer workflow
│   ├── gemini_client.py               # Gemini Vision crop diagnosis & extraction
│   ├── weather.py                     # Open-Meteo 7-day weather client
│   ├── satellite.py                   # Simulated NDVI signal (Earth Engine ready)
│   ├── advisory.py                    # Rule-based crop & regenerative advisory engine
│   ├── evidence_pdf.py                # ReportLab insurance loss-evidence PDF generator
│   ├── sample_data/                   # Sample crop images for quick testing
│   ├── Dockerfile / render.yaml       # Container & Render deployment configs
│   ├── DEPLOYMENT_GUIDE.md            # Step-by-step cloud deployment instructions
│   ├── requirements.txt               # App dependencies
│   └── README.md                      # Detailed project documentation
│
├── movie-recommending-system/         # 🎬 CineMatch Movie Recommender
│   ├── app.py                         # Streamlit UI, Altair charts & poster fetching
│   ├── movie_recomader_system.ipynb   # Preprocessing & similarity matrix notebook
│   ├── dataset/                       # TMDB 5000 movies & credits CSVs
│   ├── model/movies.pkl               # Processed movie tags & metadata
│   ├── requirements.txt               # App dependencies
│   └── README.md                      # Detailed project documentation
│
├── song-recommending-system/          # 🎵 VibeSync Indian Music Recommender
│   ├── app.py                         # Streamlit dark-mode music discovery UI
│   ├── main.py                        # FastAPI cosine-similarity & iTunes API server
│   ├── csv/                           # Spotify tracks CSV & feature engineering notebook
│   ├── model/                         # Pre-computed song dictionary & scaled vectors
│   ├── requirements.txt               # Frontend + backend dependencies
│   └── README.md                      # Detailed project documentation & API docs
│
└── whatsapp-chat-analysis/            # 💬 ChatScape WhatsApp Chat Analyzer
    ├── app.py                         # Streamlit dashboard & visualizations
    ├── preprocessor.py                # Regex parser for exported WhatsApp .txt logs
    ├── helper.py                      # Timelines, word/emoji stats & vibe metrics
    ├── .streamlit/config.toml         # Custom theme configuration
    └── README.md                      # Detailed project documentation
```

---

## 💻 How to Run Locally

Prefer to run any project on your own machine? Every project lives in its own self-contained folder.

### 1. Clone the Repository

```bash
git clone https://github.com/Aniketsingh-45/machine-learning_project.git
cd machine-learning_project
```

### 2. Choose a Project & Set Up a Virtual Environment

```bash
# Example: enter any project folder
cd life-expectancy   # or fasal-saakshi / movie-recommending-system / song-recommending-system / whatsapp-chat-analysis

# Create & activate a virtual environment
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# macOS / Linux
source venv/bin/activate
```

### 3. Install Dependencies & Launch

| Project | Install Command | Run Command | Notes |
| :--- | :--- | :--- | :--- |
| **🌍 Life Expectancy** | `pip install -r requirements.txt` | `streamlit run app.py` | Also supports Docker via `DockerFile` |
| **🌾 Fasal Saakshi** | `pip install -r requirements.txt` | `streamlit run app.py` | Runs in `[DEMO MODE]` without a key; add `GEMINI_API_KEY` in `.streamlit/secrets.toml` for live AI vision |
| **🎬 CineMatch** | `pip install -r requirements.txt` | `streamlit run app.py` | Automatically builds similarity matrix from `model/movies.pkl` on startup if `similarity.pkl` is absent |
| **🎵 VibeSync** | `pip install -r requirements.txt` | `streamlit run app.py` | `app.py` connects to the hosted Render API by default; run `uvicorn main:app --reload` to serve the API locally too |
| **💬 ChatScape** | `pip install streamlit pandas` | `python -m streamlit run app.py` | Export any WhatsApp chat (*Without Media* `.txt`) and upload it in the sidebar |

Once launched, open **`http://localhost:8501`** in your browser.

---

## 🤝 Contributing & Author

Built and maintained by **[Aniket Singh (@Aniketsingh-45)](https://github.com/Aniketsingh-45)**.

- Found a bug, have an improvement idea, or want to collaborate? Feel free to open an issue or submit a pull request in [this repository](https://github.com/Aniketsingh-45/machine-learning_project).
- If you found these projects helpful or inspiring, consider giving the repository a **⭐ star** on GitHub!
