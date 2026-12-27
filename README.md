This is a FastAPI-based web application

## 📂 Project Structure

```text
├── main.py                # FastAPI backend logic
├── static/
│   └── index.html         # Web frontend
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

## Run it

The answers come from Google's Gemini API, so you need a key of your own from Google AI Studio.

```bash
pip install -r requirements.txt
playwright install chromium
cp .env.example .env        # then put your key in .env
uvicorn main:app --env-file .env
```
