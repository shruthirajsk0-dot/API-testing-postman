# API-testing-postman
API-testing-postman-Description
# API Testing - Postman Collection

## Base URL
https://api.example.com

## Tested Endpoints
- GET /users
- POST /login
- PUT /update-profile

## How to Use
1. Download the collection file
2. Import into Postman
3. Set environment variables
4. Run collection


# API Testing Project – Postman

## 📌 Project Overview
This project contains API test cases executed using Postman.  
The purpose of this project is to validate REST API endpoints including authentication, CRUD operations, and error handling.

---

## 🛠 Tools Used
- Postman
- REST API
- JSON
- Git & GitHub

---

## 🌐 Base URL
```
  https://api.example.com
  ```

---

## 📂 Files Included
- Postman Collection JSON file
- Environment JSON file
- Test cases
- API response validations

---

## 🔍 Tested Endpoints

### 1️⃣ Authentication
- POST /login
- POST /register

### 2️⃣ User Module
- GET /users
- GET /users/{id}
- PUT /users/{id}
- DELETE /users/{id}

### 3️⃣ Product Module (if applicable)
- GET /products
- POST /products
- PUT /products/{id}
- DELETE /products/{id}

---

## ✅ Test Scenarios Covered
- Status code validation (200, 201, 400, 401, 404)
- Response time validation
- Schema validation
- Authorization token validation
- Negative testing
- Edge case testing

---

## ▶️ How to Run This Project

1. Download the collection and environment files
2. Open Postman
3. Click Import
4. Upload the JSON files
5. Select the environment
6. Run the collection using Collection Runner

---

## 📊 Sample Test Script Used

```javascript
  pm.test("Status code is 200", function () {
      pm.response.to.have.status(200);
  });
  
  pm.test("Response time is less than 500ms", function () {
      pm.expect(pm.response.responseTime).to.be.below(500);
  });
  ```
  
  ---

## 👨‍💻 Author
Shruthi CD 
QA / API Test Engineer  

---

## 📬 Contact
LinkedIn:https://www.linkedin.com/in/shruthi-cd-470b5b27b
GitHub: https://github.com/shruthirajsk0-dot
