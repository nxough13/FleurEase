<div align="center">

# 🌸 FleurEase

### *Nature's Beauty, Delivered to Your Door.*

[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://fleur-ease.vercel.app)
[![Backend on Render](https://img.shields.io/badge/Backend%20on-Render-6b46c1?style=for-the-badge&logo=render)](https://fleurease.onrender.com)

**🔗 Live Site → [https://fleur-ease.vercel.app](https://fleur-ease.vercel.app)**

---

![Hero](https://images.unsplash.com/photo-1490750967868-88aa4486c946?w=1200&q=80)

</div>

---

## 🌺 What is FleurEase?

FleurEase is a full-stack e-commerce web application for a flower shop. Users can browse flowers by occasion, add them to a cart, place orders, and receive email confirmations with PDF receipts. Admins have a full dashboard to manage products, categories, users, and view sales analytics.

Built as a school project for **ITCP318 — Integrative Programming and Technology** (2nd Year, 1st Semester, 2024).

---

## ✨ Features

### 👤 User
- Register with email (email verification required) or sign in with **Google**
- Browse and filter products by **category**, **price range**, and **star rating**
- Infinite scroll and pagination on the product listing
- Product details with image gallery and customer reviews
- Add to **cart** and **wishlist**
- Place orders and track order status
- Receive **order confirmation email with PDF receipt** attached
- Update profile, avatar, and password

### 🛠️ Admin
- Full product CRUD with **multiple image uploads** via Cloudinary
- Category management
- User management — view, edit roles, **suspend/unsuspend** with email notification
- Order management — update order status, email customer on update
- **Sales charts** — monthly line chart and date range bar chart
- Product reviews moderation

---

## 🧰 Tech Stack

### Frontend
| Tech | Purpose |
|---|---|
| **React 19** + **Vite** | UI framework and build tool |
| **React Router v7** | Client-side routing |
| **MUI v7** | Component library (DataGrid, icons, inputs) |
| **Bootstrap 5** | Layout and utility classes |
| **Framer Motion** | Animations |
| **Recharts** | Sales analytics charts |
| **React Hook Form** + **Yup** | Form validation |
| **Formik** | Form state management |
| **Axios** | HTTP requests |
| **Firebase** | Google OAuth |
| **jsPDF** + **jspdf-autotable** | PDF receipt generation |
| **React Toastify** | Toast notifications |
| **SweetAlert2** | Confirmation dialogs |

### Backend
| Tech | Purpose |
|---|---|
| **Node.js** + **Express 5** | REST API server |
| **MongoDB** + **Mongoose** | Database and ODM |
| **Cloudinary** | Image storage for products and avatars |
| **JWT** + **Cookies** | Authentication |
| **Nodemailer** | Email sending via Gmail SMTP |
| **Multer** | File upload handling |
| **bcryptjs** | Password hashing |
| **PDFKit** | Server-side PDF generation |

### Infrastructure
| Service | Role |
|---|---|
| **Vercel** | Frontend hosting |
| **Render** | Backend hosting |
| **MongoDB Atlas** | Cloud database |
| **Cloudinary** | Cloud image storage |
| **Firebase** | Google OAuth provider |
| **Gmail SMTP** | Transactional email |

---

## 🗂️ Project Structure

```
FleurEase/
├── frontend/                 # React + Vite app
│   ├── src/
│   │   ├── Components/
│   │   │   ├── Admin/        # Dashboard, products, users, orders, charts
│   │   │   ├── Cart/         # Cart, shipping, confirm order
│   │   │   ├── Layout/       # Header, footer, loader
│   │   │   ├── Order/        # Order list and details
│   │   │   ├── Product/      # Product listing and details
│   │   │   ├── Review/       # Review components
│   │   │   ├── Route/        # Protected route wrapper
│   │   │   └── User/         # Login, register, profile, wishlist
│   │   ├── Utils/            # Helper functions
│   │   ├── firebase.js       # Firebase / Google Auth config
│   │   └── App.jsx           # Routes
│   └── vercel.json           # SPA routing config
│
└── backend/                  # Node.js + Express API
    ├── config/               # Database connection + .env
    ├── controllers/          # Route logic
    ├── middlewares/          # Auth middleware
    ├── models/               # Mongoose schemas
    ├── routes/               # API routes
    └── utils/                # Email, Cloudinary, multer, bad words filter
```

---

## 🚀 Running Locally

### Prerequisites
- Node.js 18+
- MongoDB Atlas account
- Cloudinary account
- Firebase project (for Google Sign-In)
- Gmail account with App Password

### Backend
```bash
cd backend
npm install
# create backend/config/.env — see backend/config/.env.example
npm start
```

### Frontend
```bash
cd frontend
npm install
# create frontend/.env — see frontend/.env.example
npm run dev
```

### Environment Variables

**`backend/config/.env`**
```env
PORT=4001
NODE_ENV=development
DB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/FleurEase
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
JWT_SECRET=
JWT_EXPIRES_TIME=7d
COOKIE_EXPIRES_TIME=7d
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=
SMTP_PASSWORD=
SMTP_FROM_EMAIL=
SMTP_FROM_NAME=FleurEase
FRONTEND_URL=http://localhost:5173
```

**`frontend/.env`**
```env
VITE_API=http://localhost:4001/api/v1
VITE_APP_API_KEY=
VITE_APP_AUTH_DOMAIN=
VITE_APP_PROJECT_ID=
VITE_APP_STORAGE_BUCKET=
VITE_APP_MESSAGING_SENDER_ID=
VITE_APP_APP_ID=
```

---

## 📸 Screenshots

### 🏠 Homepage
> Full-width hero with real flower photography, occasions grid, featured products, and features section.

### 🛍️ Products Page
> Filter by category, price range, and rating. Infinite scroll with pagination.

### 👤 Login / Register
> Glassmorphism card over a floral background. Email/password and Google Sign-In.

### 📊 Admin Dashboard
> Sales charts, order management, product CRUD with image upload, user management.

---

<div align="center">

---

🌸 **FleurEase** — Built with love for ITCP318

**[https://fleur-ease.vercel.app](https://fleur-ease.vercel.app)**

</div>
