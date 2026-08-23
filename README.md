# 🛒 E-Commerce REST API Test Automation Suite

An end-to-end REST API regression suite for an e-commerce backend built with Postman and automated using Newman CLI.

---

## 🎯 Key Highlights

* **API Chaining:** Automatically extracts JWT Bearer tokens and dynamic IDs (`userID`, `cartID`) to pass across requests.
* **Automated Assertions:** Validates HTTP status codes (200, 201, 204), response times, JSON schemas, and payload integrity via JavaScript.
* **CLI & CI/CD:** Designed for headless execution via Newman and integrated with GitHub Actions.

---

## 📦 API Modules Covered

Targeting `https://dummyjson.com`:

| Module | Scope & Operations |
| :--- | :--- |
| **Authentication** | `/auth/login`, `/auth/me` — Token generation & Bearer header auth |
| **Products** | `/products`, `/products/:id` — CRUD operations & catalog search |
| **Users** | `/users`, `/users/:id` — Schema contract verification & profile fetch |
| **Carts** | `/carts`, `/carts/user/:id` — Dynamic user cart creation & item updates |

---

## 🔄 End-to-End Test Workflow

```text
[POST] /auth/login  ──> Save Bearer Token & User ID
                           │
[GET]  /auth/me     <──────┴─ Pass Token in Header
                           │
[GET]  /products    ──> Extract Product ID
                           │
[POST] /carts/add   ──> Create Cart for User
                           │
[DEL]  /products/1  ──> Delete Product & Assert isDeleted: true


## How to run the tests?
git clone [https://github.com/dhrub-tech/api-pulse-ecommerce.git](https://github.com/dhrub-tech/api-pulse-ecommerce.git)
cd api-pulse-ecommerce
npm install -g newman newman-reporter-htmlextra


🛠️ Tech Stack
Postman • Newman CLI • JavaScript • REST API • GitHub Actions

👨‍💻 Author
Dhrubjyoti Chattopadhyay

QA Automation Engineer | GitHub Profile🛠️ Tech Stack
Postman • Newman CLI • JavaScript • REST API • GitHub Actions

👨‍💻 Author
Dhrubjyoti Chattopadhyay

QA Automation Engineer | GitHub Profile
