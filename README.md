# Gold Analysis Agent

An intelligent agent that answers natural-language questions about the gold market by combining real-time price data, financial news, and a large language model (Google Gemini).

**Project 2** · Zahra Damirchilo

---

## Overview

The agent answers questions such as:

- "What is the current gold price?"
- "قیمت فعلی طلا چقدر است؟"
- "Is now a good time to buy gold?"
- "What's today's important gold news?"

Instead of letting the LLM guess, every answer is **grounded in real data**: the agent fetches the live gold price and the latest news before asking the model to respond, and instructs it to base the answer only on that data.

## How It Works

```
User question
      │
      ▼
Fetch live gold price (Yahoo Finance)  +  Fetch latest news (Tavily Search)
      │
      ▼
Build a structured prompt (market data + news + question + instructions)
      │
      ▼
Gemini generates a grounded answer
      │
      ▼
Return answer to user (Farsi or English, with a financial-advice disclaimer)
```

## Tech Stack

| Tool | Purpose |
|---|---|
| [yfinance](https://github.com/ranaroussi/yfinance) | Real-time and historical gold price (XAU/USD) |
| [Tavily Search API](https://tavily.com/) | Latest gold-market news |
| [Google Gemini](https://ai.google.dev/) | LLM that generates the final answer |
| [Matplotlib](https://matplotlib.org/) | 30-day gold price chart |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Loads API keys from a local `.env` file |

## Project Structure

```
.
├── gold_analysis.ipynb          # Main notebook — all project code
├── gold_agent_presentation.pptx # Presentation slides
├── gold_agent_presentation.pdf  # Presentation (PDF)
├── .env.example                 # Template for required API keys
└── README.md
```

## Setup

1. Install dependencies (also included as the first cell in the notebook):

   ```bash
   pip install yfinance tavily-python google-genai matplotlib python-dotenv
   ```

2. Create a `.env` file in the project root (use `.env.example` as a template):

   ```
   TAVILY_API_KEY=your-tavily-api-key-here
   GEMINI_API_KEY=your-gemini-api-key-here
   ```

   - Get a free Tavily key at [tavily.com](https://tavily.com/)
   - Get a free Gemini key at [aistudio.google.com](https://aistudio.google.com/)

3. Open `gold_analysis.ipynb` in Jupyter and run the cells in order.

## Key Functions

| Function | Description |
|---|---|
| `get_gold_price()` | Fetches the current gold price and its change vs. the previous trading day |
| `get_gold_news()` | Fetches and trims the latest gold-related news |
| `show_gold_chart()` | Plots a 30-day gold price chart with high/low annotations |
| `build_prompt()` | Assembles a structured, grounded prompt for the LLM |
| `gold_agent(question)` | End-to-end pipeline — the main entry point |

## Sample Output

```
Q: What is the current gold price?
The current gold price (XAU/USD) is $4036.7.

This is not financial advice.
------------------------------------------------------------
Q: قیمت فعلی طلا چقدر است؟
قیمت فعلی طلا $4035.0 دلار است.

This is not financial advice.
------------------------------------------------------------
Q: Is now a good time to buy gold?
Based on the provided data:

Gold is currently priced at $4035.0, showing a slight increase of $12.7
(0.32%) from the previous trading day. However, recent reports indicate
that gold prices slipped on Tuesday and are on track for their biggest
monthly decline since October 2008. It is also noted that gold has
recovered slightly from its year-to-date low.

This is not financial advice.
```

## Design Notes

- **Error handling**: every external call (`yfinance`, Tavily, Gemini) is wrapped in `try/except` so a single failing source doesn't crash the whole agent.
- **Prompt engineering**: the prompt is split into clearly labeled sections (`MARKET DATA`, `LATEST NEWS`, `USER QUESTION`, `INSTRUCTIONS`) so the model is grounded in real data instead of producing generic, ungrounded answers.
- **Bilingual support**: the agent automatically replies in the same language as the question (Farsi or English).
- **No hardcoded secrets**: API keys are loaded from environment variables via `.env`, which is excluded from version control.

## Possible Extensions

- Streamlit web interface for non-technical users
- Persistent conversation history
- Additional data sources (Finnhub, Alpha Vantage) for cross-validation
