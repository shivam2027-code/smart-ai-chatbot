# LangGraph Chatbot Demo

A small Streamlit chatbot project built with LangGraph and OpenAI. The repository includes a few frontend variants that demonstrate:

- a basic chatbot
- streaming responses
- persistent conversations with SQLite
- tool calling with search, calculator, and stock lookup

## Project files

- `streamlit_frontend.py`: basic chatbot UI
- `streamlit_frontend_streaming.py`: streaming response UI
- `streamlit_frontend_database.py`: persistent chat threads with SQLite
- `streamlit_frontend_tool.py`: recommended demo with tools + threads
- `langgraph_backend.py`: basic LangGraph backend
- `langgraph_database_backend.py`: LangGraph backend with SQLite checkpointing
- `langgraph_tool_backend.py`: LangGraph backend with tool calling

## Requirements

- Python 3.10+
- OpenAI API key
- Optional: Alpha Vantage API key for stock lookup

## Setup

1. Create a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Copy the example environment file and add your keys:

```bash
cp .env.example .env
```

Required variables:

- `OPENAI_API_KEY`
- `OPENAI_MODEL` is optional and defaults to `gpt-4o-mini`
- `ALPHAVANTAGE_API_KEY` is optional and only used by the stock tool

## Run

Recommended app:

```bash
streamlit run streamlit_frontend_tool.py
```

Other variants:

```bash
streamlit run streamlit_frontend.py
streamlit run streamlit_frontend_streaming.py
streamlit run streamlit_frontend_database.py
```

## Notes before publishing

- Do not commit `.env`, `chatbot.db`, or `__pycache__`.
- The stock lookup tool requires `ALPHAVANTAGE_API_KEY`.
- This repo is a demo project, so functionality is intentionally simple and split across multiple files for learning purposes.
