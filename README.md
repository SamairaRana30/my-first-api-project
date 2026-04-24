# 🚀 My First API Project (FastAPI)

This project demonstrates a minimal FastAPI application that returns a simple message on the root path.

---

## 📁 Files Included

- `main.py` - FastAPI application
- `requirements.txt` - Required Python packages

---

## 🛠️ Step-by-Step Guide

### 1. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate       # Linux/macOS
venv\Scripts\activate        # Windows
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the FastAPI app using Uvicorn

```bash
uvicorn main:app --reload
```

### 4. Test it in the browser or Swagger

- Open your browser and go to: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive API docs: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

You should see a response like:

```json
{
  "message": "🎉 Hello! This is your first FastAPI project!"
}
```

---

## ✅ You're ready to build more!
