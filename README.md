# PayFlow AI

Ask questions about digital payment transactions in plain English. It turns the question into SQL, runs it on DuckDB and explains the result, using Llama 3.3 70B on Groq.

- `payflow.ai.v2`: the current version, with a React frontend and FastAPI backend.
- `payflow.ai.v1`: the earlier Streamlit version.

## Install
You need Python 3.10+, Node.js 18+ and a [Groq API key](https://console.groq.com/).

```bash
git clone https://github.com/silentlooop/payflow.ai.git
cd payflow.ai/payflow.ai.v2/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

In `.env`, set `GROQ_API_KEY` to your key and `DATA_PATH` to `./data/upi_transactions_2024.csv`.

```bash
cd ../frontend
npm install
```

## Run
Backend, from `payflow.ai.v2/backend` with the virtual environment active:

```bash
python run.py
```

Frontend, in a second terminal from `payflow.ai.v2/frontend`:

```bash
npm run dev
```

Open http://localhost:5173. API docs are at http://localhost:8000/docs.
