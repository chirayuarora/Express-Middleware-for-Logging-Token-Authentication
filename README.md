# Express Middleware for Logging & Token Authentication

## 🧩 Overview
This project demonstrates how to create and use custom middleware functions in an Express.js application for:
- Logging incoming requests (method, URL, timestamp)
- Authenticating routes using Bearer tokens

## 🚀 Features
- Global request logging middleware
- Protected route secured with Bearer token (`mysecrettoken`)
- Public route accessible without authentication
- Proper error handling for missing or invalid tokens

## 🛠️ Setup Instructions
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/express-middleware-auth.git
Navigate to the project folder:

cd express-middleware-auth
Install dependencies:

npm install express
Run the server:

node app.js
🧪 Testing
Use curl or Postman to test the routes:

Public Route

curl http://localhost:3000/public
Protected Route

curl -H "Authorization: Bearer mysecrettoken" http://localhost:3000/protected
📜 Output Example
Logs each request with method, URL, and timestamp

Returns 401 if token is missing or incorrect

Returns success message if valid token is provided

🧠 Learning Outcome
Understand Express middleware flow

Implement request logging

Apply Bearer token authentication to secure routes