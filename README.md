# Insight Board AI

**Turn raw business data into clear, decision-ready insights.**

Insight Board AI is a full-stack analytics application that lets users upload business datasets, inspect data quality, explore KPIs and interactive charts, detect unusual patterns, ask questions about the analysis, and export a PDF report.

## Features

* **CSV and Excel uploads** — analyze `.csv`, `.xlsx`, and `.xls` datasets.
* **Data preprocessing** — clean and prepare uploaded data, handle missing values, and inspect dataset structure.
* **KPI dashboard** — calculate business metrics such as revenue, profit margin, growth, top-performing products, and categories when the uploaded data supports them.
* **Interactive visualizations** — explore trends, category comparisons, and distributions with Plotly.
* **Anomaly detection** — flag unusual revenue spikes and drops.
* **AI-assisted summaries** — generate executive-style narratives with the OpenAI API; rule-based summaries are available as a fallback when no API key is configured.
* **Recommendations** — surface suggested actions, risks, and opportunities from the analysis.
* **Manual column mapping** — map dataset columns when automatic detection needs help.
* **Dataset Q\&A assistant** — ask questions about the current analysis.
* **PDF export** — download a report of the analysis.

## Tech stack

|Layer|Technologies|
|-|-|
|Frontend|React, Vite, JavaScript, CSS|
|Backend|Python, FastAPI|
|Data processing|Pandas, NumPy|
|Visualization|Plotly|
|AI integration|OpenAI API (optional)|
|Reporting|ReportLab|
|Data input|CSV, Excel|

## Architecture

```text
User
 |
 v
React + Vite dashboard
 |
 | HTTP requests
 v
FastAPI application
 |
 +--> Data processing (Pandas / NumPy)
 +--> KPI and chart generation (Plotly)
 +--> Anomaly detection
 +--> Insights and recommendations
 +--> Dataset Q\&A
 +--> PDF report generation
 |
 v
Dashboard response
```

## Project structure

```text
insight-board-ai/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── models.py
│   ├── services/
│   │   ├── anomaly\_service.py
│   │   ├── chart\_service.py
│   │   ├── chat\_service.py
│   │   ├── data\_processor.py
│   │   ├── insight\_service.py
│   │   ├── recommendation\_service.py
│   │   └── report\_service.py
│   ├── static/
│   └── templates/
├── frontend/
│   ├── src/
│   ├── index.html
│   └── package.json
├── sample\_data/
│   └── sales\_sample.csv
├── .env.example
├── .gitignore
└── requirements.txt
```

## Run locally

### 1\. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/insight-board-ai.git
cd insight-board-ai
```

### 2\. Create and activate a Python virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3\. Install backend dependencies

```bash
pip install -r requirements.txt
```

### 4\. Build the React frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

### 5\. Configure the optional OpenAI integration

Copy `.env.example` to `.env` in the project root and add your own API key:

```env
OPENAI\_API\_KEY=your\_openai\_api\_key\_here
OPENAI\_MODEL=gpt-4o-mini
```

The OpenAI integration is optional. Without a key, the application uses its local rule-based summary fallback.

**Never commit your `.env` file or publish API keys.**

### 6\. Start the application

```bash
uvicorn app.main:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

For frontend-only development, run `npm run dev` from the `frontend/` directory in a separate terminal.

## Sample dataset

A sample sales dataset is available at [`sample\_data/sales\_sample.csv`](sample_data/sales_sample.csv). Upload it to explore the dashboard without preparing your own file.

## API endpoints

|Method|Endpoint|Description|
|-|-|-|
|`GET`|`/`|Serves the dashboard|
|`GET`|`/health`|Health check|
|`POST`|`/api/analyze`|Upload and analyze a dataset|
|`POST`|`/api/chat`|Ask a question about an analysis|
|`GET`|`/api/report/{analysis\_id}`|Export an analysis as PDF|

Interactive API documentation is available at `/docs` while the backend is running.

## \##Future Improvements

## 

## \- Persistent storage for analysis sessions

## \- User authentication and saved dashboards

## \- More configurable KPI definitions

## \- Additional export formats and deployment options

## 

## \---

## 

## \## Application Screenshots

## 

## \### Dashboard Overview

## 

## !\[Dashboard Overview](screenshots/dashboard-overview.png)

## 

## \### Analytics and Visualizations

## 

## !\[Analytics Charts](screenshots/analytics-charts.png)

## 

## \---

## 

## \## Author

## 

## \*\*Shaik Afsha Zareen Desai\*\*

## 

## \- GitHub: https://github.com/shaikafshazareendesai

## \- LinkedIn: https://www.linkedin.com/in/shaik-afsha-zareen-desai-/

## 

## \---

## 

## If you find this project useful, feel free to explore the code and share feedback.

