## 🧱 Prerequisites

- Python 3.8 or later  
- VS Code installed  
- MySQL installed (local or hosted)

---

## 🔧 Step 1: Create a Project Folder and Virtual Environment

```bash
mkdir fastapi-backend
cd fastapi-backend
python -m venv venv
```

Activate the virtual environment:

- **Windows**:
  ```bash
  venv\Scripts\activate
  ```

- **Mac/Linux**:
  ```bash
  source venv/bin/activate
  ```

You should now see `(venv)` in your terminal.

---

## 📦 Step 2: Install Required Libraries

```bash
pip install fastapi uvicorn pydantic mysql-connector-python python-dotenv
```

### 🔍 What These Libraries Do:

- **fastapi**: The web framework used to build APIs. Fast and async-ready.
- **uvicorn**: ASGI server to run your FastAPI app.
- **pydantic**: Used by FastAPI to validate and parse incoming data using Python type hints.
- **mysql-connector-python**: Lets your app connect to a MySQL database.
- **python-dotenv**: Helps manage environment variables securely from a `.env` file.

---

## 🧪 Step 3: Basic Project Structure

```
fastapi-backend/
│
├── app/
│   ├── main.py
│   ├── models.py
│   ├── database.py
│   └── schemas.py
├── .env
└── requirements.txt
```

---

## ⚙️ Step 4: Sample Files

### `.env`

```env
DB_HOST=localhost
DB_PORT=3306
DB_NAME=testdb
DB_USER=root
DB_PASS=password
```

### `database.py`

```python
import mysql.connector
import os
from dotenv import load_dotenv

load_dotenv()

def get_connection():
    return mysql.connector.connect(
        host=os.getenv("DB_HOST"),
        port=os.getenv("DB_PORT"),
        database=os.getenv("DB_NAME"),
        user=os.getenv("DB_USER"),
        password=os.getenv("DB_PASS")
    )
```

### `main.py`

```python
from fastapi import FastAPI
from app import database

app = FastAPI()

@app.get("/")
def read_root():
    conn = database.get_connection()
    cursor = conn.cursor()
    cursor.execute("SELECT 'Hello from MySQL!'")
    result = cursor.fetchone()
    cursor.close()
    conn.close()
    return {"message": result[0]}
```

---

## 🚀 Step 5: Run the App

- To run with default port 8000:
```bash
uvicorn app.main:app --reload
```
Go to [http://localhost:8000](http://localhost:8000) in your browser.

- To run with a custom port:
```bash
uvicorn app.main:app --reload --port 9000
```
Go to [http://localhost:9000](http://localhost:9000) in your browser.


---

## 🧠 VS Code Extensions to Install

Install these from the Extensions panel:

- **Python** (by Microsoft): Syntax highlighting, linting, IntelliSense
- **Pylance**: Fast and rich type checking
- **dotenv**: Syntax support for `.env` files
- **REST Client**: Test your APIs right inside VS Code
- **Auto Rename Tag** (optional, for HTML editing)
- **Path Intellisense**: Easier imports with auto-complete
- **Prettier** or **Black Formatter**: For consistent code formatting

---

## 💡 Pro Tips

- Always use `.env` to store secrets.
- Add `venv/` and `.env` to `.gitignore`.
- Use `requirements.txt` to keep track of installed packages:

```bash
pip freeze > requirements.txt
```
- To install dependencies from `requirements.txt` when moving to a different workspace:
```bash
pip install -r requirements.txt
```
- Use `pydantic` models to validate request and response data.
