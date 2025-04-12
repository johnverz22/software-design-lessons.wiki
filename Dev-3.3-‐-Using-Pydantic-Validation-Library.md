## 📘 What is Pydantic?

- A data validation library for Python  
- Used in FastAPI to define expected structure for incoming JSON  
- Automatically raises errors if the data is invalid  

---

## ✅ Why Use Pydantic in FastAPI?

- Ensures that clients (like your Flutter app) send correct data  
- Prevents crashes from bad input  
- Generates interactive API docs with validation rules  
- Supports default values and type conversion  

---

## 🧱 Basic Pydantic Model

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    email: str
    age: int
```

This means:
- JSON must include `name`, `email`, and `age`
- `name` and `email` must be strings
- `age` must be an integer

---

## 💡 FastAPI Endpoint with Pydantic

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    email: str
    age: int

@app.post("/users")
def create_user(user: User):
    return {"message": f"User {user.name} created", "data": user}
```

---

## 🔄 Matching JSON in Flutter

Flutter must send this:

```dart
jsonEncode({
  "name": "Alice",
  "email": "alice@example.com",
  "age": 25,
});
```

---

## 🔁 What Happens on Bad Input?

### Example:

```json
{
  "name": "Alice",
  "email": "alice@example.com"
  // missing age
}
```

FastAPI will return:

```json
{
  "detail": [
    {
      "loc": ["body", "age"],
      "msg": "field required",
      "type": "value_error.missing"
    }
  ]
}
```

Status code: `422 Unprocessable Entity`

---

## 🔧 Add Validation Rules

```python
from pydantic import BaseModel, EmailStr, Field

class User(BaseModel):
    name: str = Field(min_length=2, max_length=50)
    email: EmailStr
    age: int = Field(gt=0, lt=150)
```

- `EmailStr` ensures valid email format  
- `gt=0` means age must be greater than 0  
- `lt=150` sets an upper limit on age  
- `min_length`/`max_length` restricts name length

---

## 🚀 Add Optional and Default Fields

```python
from typing import Optional

class User(BaseModel):
    name: str
    email: EmailStr
    age: int
    bio: Optional[str] = "No bio provided"
```

- If `bio` is missing, FastAPI fills in `"No bio provided"`

---

## ✅ Practical Use Cases for You

### 1. Validate Flutter form inputs
Make sure your backend rejects invalid email or age values.

### 2. API error feedback
Show error messages in Flutter if `422` is returned.

### 3. Maintain data integrity
Prevent backend from storing broken or incomplete data.

---

## 🧪 Test it with Swagger UI

1. Start your FastAPI server  
2. Visit `http://localhost:8000/docs`  
3. Try sending valid and invalid JSON to test validation