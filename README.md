# 🌍 AI Trip Planner

An agentic AI application that plans trips for you — ask it something like _"Plan a trip to Goa for 5 days"_ and it uses live weather, places, and currency-conversion tools to put together a real answer.

Built with **LangGraph** + **LangChain** (Groq LLM) for the agent, **FastAPI** for the backend, and **Streamlit** for the chat UI.

## ✨ Features

- Conversational trip-planning agent powered by LangGraph's `StateGraph`
- Tool-calling agent with access to:
  - Weather lookup (OpenWeatherMap)
  - Place search (Google Places / Foursquare)
  - Expense & currency calculations (Exchange Rate API)
  - Web search (Tavily)
- FastAPI backend exposing a `/query` endpoint
- Streamlit chat interface for interacting with the agent
- Auto-generated agent graph visualization (`my_graph.png`)

## 🧱 Project Structure

```
TripPlanner/
├── agent/                  # LangGraph agent workflow
├── config/                 # LLM & app configuration (config.yaml)
├── prompt_library/         # System prompts
├── tools/                  # Agent tools (weather, places, currency, calculator)
├── utils/                  # Helper utilities (model loader, config loader, etc.)
├── main.py                 # FastAPI backend entrypoint
├── streamlit_app.py        # Streamlit frontend
├── requirements.txt
├── setup.py
├── .env.example             # Template for required environment variables
└── .gitignore
```

## ⚙️ Prerequisites

- Python 3.10+ (project was developed with the version in `.python-version`)
- API keys for the services listed below

## 🔑 Environment Variables

This project needs several API keys, provided via a `.env` file **that is never committed to GitHub**.

1. Copy the example file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and fill in your own keys:
   ```
   GROQ_API_KEY=your_key_here
   GOOGLE_API_KEY=your_key_here
   GPLACES_API_KEY=your_key_here
   FOURSQUARE_API_KEY=your_key_here
   TAVILY_API_KEY=your_key_here
   OPENWEATHERMAP_API_KEY=your_key_here
   EXCHANGE_RATE_API_KEY=your_key_here
   ```

Get keys from:

- Groq → https://console.groq.com
- Google Cloud (Places API) → https://console.cloud.google.com
- Foursquare → https://developer.foursquare.com
- Tavily → https://tavily.com
- OpenWeatherMap → https://openweathermap.org/api
- ExchangeRate-API → https://www.exchangerate-api.com

## 🚀 Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Create and activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

## ▶️ Running the app

**1. Start the FastAPI backend:**

```bash
uvicorn main:app --reload --port 8000
```

**2. In a separate terminal, start the Streamlit frontend:**

```bash
streamlit run streamlit_app.py
```

The Streamlit app talks to the FastAPI backend at `http://localhost:8000` by default.

Open the Streamlit URL shown in your terminal (usually `http://localhost:8501`) and start chatting, e.g.:

> Plan a trip to Goa for 5 days

## 🔒 Security Note

- `.env` is listed in `.gitignore` and is **never pushed to GitHub**.
- Only `.env.example` (with empty placeholder values) is committed, so anyone cloning the repo knows which keys they need to supply themselves.
- If you ever accidentally commit real keys, rotate/regenerate them immediately at the provider's dashboard, since removing them from a new commit does not remove them from Git history.

## 🛠️ Tech Stack

- Python
- LangChain / LangGraph
- Groq (LLM inference)
- FastAPI
- Streamlit
- Various APIs: OpenWeatherMap, Google Places, Foursquare, Tavily, ExchangeRate-API

## 📄 License

Add your preferred license here (e.g. MIT).
