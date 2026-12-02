# Syntecxhub News Intelligence Dashboard

Automated news monitoring and AI-powered article classification dashboard built with **React**, **Vite**, **Flask**, **MySQL**, and **scikit-learn**.

---

## Key Features

- **Automated RSS News Scraping** (`scraper/scraper.py`): Collects headlines, links, and publish dates from **BBC**, **The Guardian**, and **NPR** using `requests` and `BeautifulSoup4`.
- **AI Category Classification** (`scraper/ai_classifier.py`): Classifies articles by headline using `TfidfVectorizer` and `LogisticRegression` (`scikit-learn`).
- **REST API** (`backend/app.py`): Flask + Flask-CORS API backed by MySQL (`news_database.articles`), serving articles via `GET /api/news`.
- **Interactive Dashboard** (`frontend/src/App.jsx`):
  - Live article search by title
  - Filter by news source and predicted category
  - Summary statistics for total articles, sources, and categories
  - One-click refresh

---

## Project Structure

```text
Syntecxhub_News-Intelligence-Dashboard/
├── backend/
│   ├── app.py              # Flask API server (/, /api/news)
│   ├── Procfile            # Gunicorn process configuration
│   └── requirements.txt    # Flask, flask-cors, mysql-connector-python, gunicorn
├── frontend/
│   ├── src/
│   │   ├── App.jsx         # Main News Intelligence Dashboard UI
│   │   ├── App.css         # Dashboard styles
│   │   └── main.jsx
│   ├── package.json        # React 19, Vite 8, Axios, Oxlint
│   └── README.md
├── scraper/
│   ├── ai_classifier.py    # TF-IDF + LogisticRegression headline classifier
│   ├── scraper.py          # RSS scraper (BBC, The Guardian, NPR) -> MySQL
│   ├── scheduler.py        # Scheduled scraping runner
│   ├── update_categories.py
│   └── test_db.py
└── data/
    └── news.csv
```

---

## Running Locally

### 1. Backend (Flask API)
Configure MySQL environment variables (`MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`), then run:

```bash
cd backend
pip install -r requirements.txt
python app.py
```

### 2. Scraper
```bash
cd scraper
python scraper.py
```

### 3. Frontend (Vite)
```bash
cd frontend
npm install
npm run dev
```

### Build & Lint (Frontend)
```bash
cd frontend
npm run lint
npm run build
```
