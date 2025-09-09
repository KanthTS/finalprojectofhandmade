# Craftify – Handmade Products Marketplace (MERN stack)

Craftify is a **mini e-commerce platform** that empowers students and local artisans to showcase and sell handmade products like paintings, jewelry, crafts, and home décor. It is built with a **MERN stack** (MongoDB, Express, React, Node.js).

---

## 🚀 Features

* 🏠 Homepage product gallery with categories & featured products
* 🔍 Search & filter by category, price, or keywords
* 📦 Product details with seller info, price, description, reviews
* 🛒 Cart + mock checkout
* 👩‍🎨 Seller dashboard to add, edit, and delete products
* 🔑 User authentication (buyer & seller roles)
* ⭐ Ratings & reviews
* 📸 Image upload for products
* 🤖 Planned: AI description generator & chatbot recommendations

---

## 📂 Project Structure

```
craftify/
├─ backend/            # Express + MongoDB (API)
│  ├─ src/
│  │  ├─ models/       # Mongoose schemas
│  │  ├─ routes/       # API routes (auth, products, reviews, uploads)
│  │  ├─ middlewares/  # Auth middleware
│  │  └─ app.js        # Main Express app
│  ├─ db/seed.js       # Seed script
│  ├─ uploads/         # Uploaded images
│  └─ .env.example
│
├─ frontend/           # React + Vite (UI)
│  ├─ src/
│  │  ├─ components/   # Reusable UI
│  │  ├─ pages/        # Pages (Home, ProductDetails, Cart, Dashboard, Auth)
│  │  ├─ context/      # Context API for auth & cart
│  │  ├─ services/     # Axios API calls
│  │  └─ App.jsx       # Main app
│  └─ .env.example
│
└─ README.md           # This file
```

---

## 🛠️ Tech Stack

* **Frontend**: React (Vite), Tailwind CSS, React Router, Axios, Context API
* **Backend**: Node.js, Express, MongoDB, Mongoose, Multer, JWT, Bcrypt
* **Database**: MongoDB (local or Atlas)

---

## ⚙️ Setup & Installation

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/craftify.git
cd craftify
```

### 2. Setup Backend

```bash
cd backend
npm install
cp .env.example .env   # update values
npm run seed           # seed database
npm run dev            # start server (http://localhost:4000)
```

### 3. Setup Frontend

```bash
cd frontend
npm install
cp .env.example .env   # set API base URL
npm run dev            # start dev server (http://localhost:5173)
```

---

## 🔑 API Endpoints (Backend)

### Auth

* `POST /api/auth/register`
* `POST /api/auth/login`

### Products

* `GET /api/products`
* `GET /api/products/:id`
* `POST /api/products` (seller)
* `PUT /api/products/:id` (seller)
* `DELETE /api/products/:id` (seller)

### Reviews

* `POST /api/reviews/:productId`

### Uploads

* `POST /api/upload`

---

## 🌱 Sample Accounts

```
Seller → email: seller@demo.com | password: password123
Buyer  → email: buyer@demo.com  | password: password123
```

---

## 📌 Next Steps / Improvements

* Pagination & infinite scroll
* Wishlist feature
* Admin role for moderation
* AI product description generator
* AI chatbot for buyer recommendations
* PWA (offline support)

---

## 📜 License

MIT © Lakshmi Kanth
