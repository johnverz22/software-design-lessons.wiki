<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>📦 What is JSON?</h2>
<p><strong>JSON (JavaScript Object Notation)</strong> is a lightweight format used to exchange data between a <strong>client</strong> and a <strong>server</strong>.</p>
<hr>
<h2>✅ Why JSON?</h2>
<ul>
<li>
<p>Easy to read and write</p>
</li>
<li>
<p>Supported by almost all programming languages</p>
</li>
<li>
<p>Maps directly to dictionaries (Python) and maps (Dart in Flutter)</p>
</li>
</ul>
<hr>
<h2>🔍 Example JSON</h2>
<pre><code class="language-json">{
  "name": "Alice",
  "age": 25,
  "email": "alice@example.com"
}
</code></pre>
<hr>
<h2>🚦 Common HTTP Request Types</h2>

Method | Use Case | Flutter Function
-- | -- | --
GET | Retrieve data | http.get()
POST | Send new data | http.post()
PUT | Update existing data | http.put()
PATCH | Partially update existing data | http.patch()
DELETE | Delete data | http.delete()


<hr>
<h2>🔁 JSON in API Communication</h2>
<p><img src="https://www.trccompsci.online/mediawiki/images/2/22/Restmodel.jpg" alt="client-server-json"></p>
<h3>1. Client (Flutter) Sends JSON to Server</h3>
<pre><code class="language-dart">final response = await http.post(
  Uri.parse('http://localhost:8000/users'),
  headers: {"Content-Type": "application/json"},
  body: jsonEncode({
    "name": "Alice",
    "email": "alice@example.com"
  }),
);
</code></pre>
<hr>
<h3>2. Server (FastAPI) Receives and Responds with JSON</h3>
<pre><code class="language-python">from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    email: str

@app.post("/users")
def create_user(user: User):
    return {"message": f"User {user.name} created"}
</code></pre>
<hr>
<h2>🧪 How to Test FastAPI JSON Endpoints (Using Swagger UI)</h2>
<p>FastAPI provides built-in interactive docs at:</p>
<pre><code>http://localhost:8000/docs
</code></pre>
<h3>✅ Steps to Test:</h3>
<ol>
<li>
<p>Start your server:</p>
</li>
</ol>
<pre><code class="language-bash">uvicorn app.main:app --reload
</code></pre>
<ol start="2">
<li>
<p>Go to:<br>
<code inline="">http://localhost:8000/docs</code></p>
</li>
<li>
<p>Find <code inline="">POST /users</code></p>
</li>
<li>
<p>Click <strong>"Try it out"</strong></p>
</li>
<li>
<p>Enter this JSON:</p>
</li>
</ol>
<pre><code class="language-json">{
  "name": "Alice",
  "email": "alice@example.com"
}
</code></pre>
<ol start="6">
<li>
<p>Click <strong>"Execute"</strong></p>
</li>
<li>
<p>You'll see:</p>
<ul>
<li>
<p>Request payload</p>
</li>
<li>
<p>Response from FastAPI</p>
</li>
<li>
<p>Status code (like <code inline="">200</code>)</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>🔄 Response Example from FastAPI</h2>
<pre><code class="language-json">{
  "message": "User Alice created"
}
</code></pre>
<p>Your Flutter client will receive this and can update the UI based on it.</p>
<hr>
<h2>💡 Tips</h2>
<ul>
<li>
<p>Use <code inline="">Content-Type: application/json</code> in headers</p>
</li>
<li>
<p>Validate inputs using Pydantic models</p>
</li>
<li>
<p>Use <code inline="">jsonEncode()</code> to convert Dart objects to JSON</p>
</li>
<li>
<p>Use <code inline="">/docs</code> to test and debug your FastAPI endpoints</p>
</li>
</ul>
<hr>
<p>Want a visual guide showing all request types in action from Flutter to FastAPI?</p></body></html><!--EndFragment-->
</body>
</html>