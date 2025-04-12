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
pip install fastapi uvicorn pydantic
```

### 🔍 What These Libraries Do:

- **fastapi**: The web framework used to build APIs. Fast and async-ready.
- **uvicorn**: ASGI server to run your FastAPI app.
- **pydantic**: Used by FastAPI to validate and parse incoming data using Python type hints.

---

## 🧪 Step 3: Basic Project Structure

```
fastapi-backend/
│
├── app/
│   ├── main.py
├── .env
└── requirements.txt
```

---


### `main.py`

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    is_done: bool = False

items = []

@app.get("/")
def root():
    return {"message": "Hello World"}

@app.post("/items/")
def create_item(item: Item):
    items.append(item)
    return items

@app.get("/items", response_model=list[Item])
def list_items(limit: int = 10):
    return items[0:limit]

@app.get("/items/{item_id}", response_model=Item)
def get_item(item_id: int) -> Item:
    if item_id < len(items):
        return items[item_id]
    else:
        raise HTTPException (status_code=404, detail="Item not found")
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

- To expose the server to the local area network so it will be easy to integrate with mobile app:
```bash
uvicorn app.main:app --host 0.0.0.0 --port 80 --reload   
```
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
