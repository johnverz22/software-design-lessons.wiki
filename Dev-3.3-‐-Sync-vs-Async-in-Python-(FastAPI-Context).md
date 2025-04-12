## 📘 What Does “Synchronous” Mean?

### ✅ `def` = **Synchronous Function**

- Executes one line at a time, **blocking** the program until each step finishes
- Waits for one task to finish before starting another
- Easier to write and debug

### 🧠 Example:

```python
def get_data():
    data = slow_database_query()
    return data
```

While `slow_database_query()` runs, everything else waits.

---

## ⚡ What Does “Asynchronous” Mean?

### ✅ `async def` = **Asynchronous Function**

- Lets your app **do something else** while waiting
- Doesn’t block the program
- Needs `await` for operations like HTTP calls, DB queries, etc.

### 🧠 Example:

```python
import httpx

async def get_data():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://example.com/data")
        return response.json()
```

Here, the app can handle other requests while waiting for the network response.

---

## 🔄 Comparison Table

| Feature                  | Synchronous (`def`)        | Asynchronous (`async def`)      |
|--------------------------|----------------------------|----------------------------------|
| Blocking                 | Yes                        | No                               |
| Performance under load   | Slower                     | Faster for I/O-heavy workloads   |
| Code complexity          | Easier                     | Slightly more complex            |
| Use cases                | Simple logic, CPU-bound     | I/O-bound (DB, APIs, files)      |

---

## 🛠️ Application in FastAPI

### Synchronous Endpoint

```python
@app.get("/hello")
def say_hello():
    return {"message": "Hello!"}
```

Use this for:
- Simple logic
- No database or network access

---

### Asynchronous Endpoint

```python
@app.get("/data")
async def fetch_data():
    result = await get_slow_data()
    return {"data": result}
```

Use this for:
- Async DB calls
- External APIs
- File reads/writes

---

## 🧪 Real-World Use Cases

| Use Case                    | Function Type |
|----------------------------|---------------|
| Return current time         | `def`         |
| Insert data into SQL DB     | `async def`   |
| Fetch user from API         | `async def`   |
| Perform calculations        | `def`         |
| Read large file             | `async def`   |

---

## 🔍 When NOT to Use Async

- Don’t use `async def` if you’re not using `await` inside.
- Avoid mixing sync libraries in async functions — it breaks performance.

---

## ✅ Final Tips

- Use `async def` for routes that talk to the database, filesystem, or APIs.
- Keep `def` for logic-heavy, isolated functions that don’t wait on anything.
- FastAPI can handle **both** — mix and match depending on the job.