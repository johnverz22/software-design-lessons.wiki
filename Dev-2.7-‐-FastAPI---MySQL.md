## Prerequisites
- Python installed (version 3.8 or higher)
- MySQL database setup
- FastAPI and Uvicorn installed

## Step 1: Install Dependencies
```bash
pip install fastapi uvicorn aiomysql
```

## Step 2: Connect to MySQL
Ensure you have a MySQL database ready and note down the **host, user, password, and database name**.

### Create `database.py`
```python
import aiomysql
import asyncio

async def get_db():
    pool = await aiomysql.create_pool(
        host="your_mysql_host",
        user="your_mysql_user",
        password="your_mysql_password",
        db="your_database_name",
        autocommit=True
    )
    return pool
```

## Step 3: Create FastAPI Application

### Create `main.py`
```python
from fastapi import FastAPI, Depends
import aiomysql
from database import get_db

app = FastAPI()

# Create a table if not exists
async def create_table():
    pool = await get_db()
    async with pool.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("""
                CREATE TABLE IF NOT EXISTS items (
                    id INT AUTO_INCREMENT PRIMARY KEY,
                    name VARCHAR(255) NOT NULL,
                    price FLOAT NOT NULL
                )
            """)

@app.on_event("startup")
async def startup():
    await create_table()

# Create an item
@app.post("/items/")
async def create_item(item: dict, db=Depends(get_db)):
    async with db.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("INSERT INTO items (name, price) VALUES (%s, %s)", (item["name"], item["price"]))
            await conn.commit()
            return {"message": "Item created"}

# Read all items
@app.get("/items/")
async def get_items(db=Depends(get_db)):
    async with db.acquire() as conn:
        async with conn.cursor(aiomysql.DictCursor) as cur:
            await cur.execute("SELECT * FROM items")
            items = await cur.fetchall()
            return items

# Read a single item
@app.get("/items/{item_id}")
async def get_item(item_id: int, db=Depends(get_db)):
    async with db.acquire() as conn:
        async with conn.cursor(aiomysql.DictCursor) as cur:
            await cur.execute("SELECT * FROM items WHERE id = %s", (item_id,))
            item = await cur.fetchone()
            if item:
                return item
            return {"error": "Item not found"}

# Update an item
@app.put("/items/{item_id}")
async def update_item(item_id: int, item: dict, db=Depends(get_db)):
    async with db.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("UPDATE items SET name=%s, price=%s WHERE id=%s", (item["name"], item["price"], item_id))
            await conn.commit()
            return {"message": "Item updated"}

# Delete an item
@app.delete("/items/{item_id}")
async def delete_item(item_id: int, db=Depends(get_db)):
    async with db.acquire() as conn:
        async with conn.cursor() as cur:
            await cur.execute("DELETE FROM items WHERE id = %s", (item_id,))
            await conn.commit()
            return {"message": "Item deleted"}
```

## Step 4: Run the FastAPI Server
```bash
uvicorn main:app --reload
```

## Step 5: Test API Endpoints
Open `http://127.0.0.1:8000/docs` in your browser to test the API using Swagger UI.

### Example API Calls:
- **Create an Item:** `POST /items/` with JSON body `{"name": "Laptop", "price": 1000}`
- **Get All Items:** `GET /items/`
- **Get One Item:** `GET /items/{item_id}`
- **Update an Item:** `PUT /items/{item_id}` with updated JSON body
- **Delete an Item:** `DELETE /items/{item_id}`

