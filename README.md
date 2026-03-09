# 🏋️ IRONFORGE — Elite Gym Training Shop

A full-stack e-commerce web application for a gym equipment store, built with **Node.js + Express + MongoDB** (backend) and **Vanilla HTML/CSS/JS** (frontend).

---

## 📁 Project Structure

```
ironforge/
├── backend/
│   ├── config/
│   │   ├── db.js              # MongoDB connection
│   │   └── seed.js            # Database seeder
│   ├── controllers/
│   │   ├── authController.js  # Register, login, profile
│   │   ├── productController.js
│   │   ├── orderController.js
│   │   └── userController.js
│   ├── middleware/
│   │   ├── auth.js            # JWT protect + adminOnly
│   │   └── errorHandler.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── Order.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── products.js
│   │   ├── orders.js
│   │   └── users.js
│   ├── uploads/               # Product images (multer)
│   └── server.js              # Entry point
│
├── frontend/
│   ├── public/
│   │   ├── css/
│   │   │   └── style.css
│   │   ├── js/
│   │   │   ├── api.js         # API service layer
│   │   │   └── app.js         # Main app logic
│   │   └── index.html         # Main shop page
│   └── pages/
│       └── admin.html         # Admin dashboard
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Quick Start

### 1. Prerequisites
- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/try/download/community) (local) or [MongoDB Atlas](https://www.mongodb.com/atlas) (cloud)

### 2. Clone & Install

```bash
git clone https://github.com/YOUR_USERNAME/ironforge.git
cd ironforge
npm install
```

### 3. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and set your values:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/ironforge
JWT_SECRET=your_super_secret_key_here
JWT_EXPIRE=30d
ADMIN_EMAIL=admin@ironforge.com
ADMIN_PASSWORD=admin123
```

### 4. Seed the Database

```bash
npm run seed
```

This creates:
- ✅ 10 sample products (featured + best sellers)
- ✅ 1 admin user (credentials from `.env`)

### 5. Start the Server

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Server runs at: `http://localhost:5000`

### 6. Open the Frontend

Open `frontend/public/index.html` directly in a browser **or** serve it:

```bash
# Quick static serve (optional)
npx serve frontend/public
```

---

## 🔑 Admin Access

After seeding, log in at the shop with:

| Field    | Value                         |
|----------|-------------------------------|
| Email    | `admin@ironforge.com`         |
| Password | `admin123`                    |

Once logged in, an **Admin** button appears in the nav → takes you to `/pages/admin.html`.

---

## 📡 API Endpoints

### Auth
| Method | Endpoint            | Description        | Auth  |
|--------|---------------------|--------------------|-------|
| POST   | `/api/auth/register`| Register user      | No    |
| POST   | `/api/auth/login`   | Login              | No    |
| GET    | `/api/auth/me`      | Get profile        | Yes   |
| PUT    | `/api/auth/me`      | Update profile     | Yes   |

### Products
| Method | Endpoint                     | Description          | Auth  |
|--------|------------------------------|----------------------|-------|
| GET    | `/api/products`              | List products        | No    |
| GET    | `/api/products/:id`          | Get product          | No    |
| GET    | `/api/products/categories`   | Category counts      | No    |
| POST   | `/api/products`              | Create product       | Admin |
| PUT    | `/api/products/:id`          | Update product       | Admin |
| DELETE | `/api/products/:id`          | Delete product       | Admin |
| POST   | `/api/products/:id/reviews`  | Add review           | User  |

### Orders
| Method | Endpoint                  | Description          | Auth  |
|--------|---------------------------|----------------------|-------|
| POST   | `/api/orders`             | Place order          | User  |
| GET    | `/api/orders/my`          | My orders            | User  |
| GET    | `/api/orders/:id`         | Get order            | User  |
| PUT    | `/api/orders/:id/pay`     | Mark paid            | User  |
| GET    | `/api/orders`             | All orders           | Admin |
| PUT    | `/api/orders/:id/status`  | Update status        | Admin |
| GET    | `/api/orders/stats`       | Dashboard stats      | Admin |

### Users (Admin)
| Method | Endpoint          | Description  | Auth  |
|--------|-------------------|--------------|-------|
| GET    | `/api/users`      | All users    | Admin |
| GET    | `/api/users/:id`  | Get user     | Admin |
| PUT    | `/api/users/:id`  | Update user  | Admin |
| DELETE | `/api/users/:id`  | Delete user  | Admin |

---

## 🛠️ Features

### Shop (Frontend)
- 🏪 Product listings with real-time API data
- 🔍 Category filtering
- 🛒 Cart with localStorage persistence
- 🔐 User registration & login (JWT)
- 📦 Checkout with shipping form
- 📬 Order placement to backend

### Admin Dashboard
- 📊 Revenue, orders, pending stats
- 📦 Product CRUD (create / delete)
- 🛒 Order management with status updates
- 👥 User management

---

## 🌐 Deploy to Production

### Backend (Railway / Render / Heroku)
1. Push to GitHub
2. Connect repo to Railway/Render
3. Set environment variables in platform dashboard
4. Set `NODE_ENV=production` and `MONGO_URI` to Atlas connection string

### Frontend (Netlify / Vercel / GitHub Pages)
1. Update `API_BASE` in `frontend/public/js/api.js` to your deployed backend URL
2. Deploy `frontend/public/` folder to Netlify or Vercel

---

## 🧰 Tech Stack

| Layer     | Technology              |
|-----------|-------------------------|
| Backend   | Node.js, Express.js     |
| Database  | MongoDB + Mongoose      |
| Auth      | JWT + bcryptjs          |
| Frontend  | HTML5, CSS3, Vanilla JS |
| Dev Tools | nodemon, dotenv, morgan |

---

## 📄 License

MIT © IRONFORGE 2026
