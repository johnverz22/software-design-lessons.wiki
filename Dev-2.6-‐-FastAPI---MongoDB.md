## Prerequisites
- Python installed (version 3.8 or higher)
- MongoDB Atlas account
- FastAPI and Uvicorn installed

## Step 1: Install Dependencies
```bash
pip install fastapi uvicorn motor
```

## Step 2: Connect to [MongoDB Atlas](https://www.mongodb.com/atlas)
Sign up on [MongoDB Atlas](https://www.mongodb.com/atlas) and create a cluster.

### Get Connection String:
1. Go to **Database Deployments** > **Connect**
2. Choose **Connect your application**
3. Copy the **connection string** (replace `<password>` with your database password)

### Create `database.py`
```python
from motor.motor_asyncio import AsyncIOMotorClient

MONGO_URI = "your_mongodb_connection_string"
client = AsyncIOMotorClient(MONGO_URI)
db = client.mydatabase  # Replace with your database name
collection = db.mycollection  # Replace with your collection name
```

## Step 3: Create FastAPI Application

### Create `main.py`
```python
from fastapi import FastAPI
from database import collection
from bson import ObjectId

app = FastAPI()

# Helper function to convert MongoDB document

def serialize_doc(doc):
    doc["_id"] = str(doc["_id"])
    return doc

# Create a document
@app.post("/items/")
async def create_item(item: dict):
    result = await collection.insert_one(item)
    return {"_id": str(result.inserted_id)}

# Read all documents
@app.get("/items/")
async def get_items():
    items = await collection.find().to_list(100)
    return [serialize_doc(item) for item in items]

# Read a single document
@app.get("/items/{item_id}")
async def get_item(item_id: str):
    item = await collection.find_one({"_id": ObjectId(item_id)})
    if item:
        return serialize_doc(item)
    return {"error": "Item not found"}

# Update a document
@app.put("/items/{item_id}")
async def update_item(item_id: str, item: dict):
    result = await collection.update_one({"_id": ObjectId(item_id)}, {"$set": item})
    if result.modified_count:
        return {"message": "Item updated"}
    return {"error": "Item not found"}

# Delete a document
@app.delete("/items/{item_id}")
async def delete_item(item_id: str):
    result = await collection.delete_one({"_id": ObjectId(item_id)})
    if result.deleted_count:
        return {"message": "Item deleted"}
    return {"error": "Item not found"}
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