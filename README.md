<p align="center">
  <img src="frontend/public/fabicon_logo.png" alt="Appointy Logo" width="80" />
</p>

<h1 align="center">Appointy</h1>

<p align="center">
  <strong>A Modern Full-Stack Doctor Appointment Booking Platform</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19.1-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Razorpay-Payments-0C2451?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay" />
  <img src="https://img.shields.io/badge/Cloudinary-Media-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" />
</p>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Key Features](#-key-features)
- [API Endpoints](#-api-endpoints)
- [Project Setup](#-project-setup)
- [Environment Variables](#-environment-variables)
- [Folder Structure](#-folder-structure)


---

## 🏥 Overview

**Appointy** is a production-ready, full-stack healthcare appointment scheduling platform built on the **MERN stack**. It connects patients with doctors through a seamless booking experience and provides a powerful admin panel for managing the entire healthcare ecosystem.

The application features **three distinct portals** — Patient, Doctor, and Admin — each with role-based authentication and tailored dashboards. Patients can browse doctors by specialty, book time slots, and pay securely via **Razorpay**. Doctors manage their schedules and track earnings. Admins oversee the entire operation with real-time analytics.

### 🎯 Why Appointy?

| Problem | Solution |
|---|---|
| Manual appointment scheduling is slow | One-click online booking with real-time slot availability |
| No visibility into doctor schedules | Doctors manage their own availability in real-time |
| Payment collection is fragmented | Integrated Razorpay gateway for seamless payments |
| Admin lacks operational insights | Dashboard with live stats — doctors, patients, revenue |

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 19, Vite, Tailwind CSS | Patient-facing SPA |
| **Admin Panel** | React 19, Vite, Tailwind CSS | Admin & Doctor dashboard |
| **Backend** | Node.js, Express 5 | REST API server |
| **Database** | MongoDB Atlas, Mongoose | Data persistence |
| **Authentication** | JWT (JSON Web Tokens) | Stateless auth across all portals |
| **Payments** | Razorpay | Online payment processing |
| **Media Storage** | Cloudinary | Doctor & user profile image uploads |
| **Validation** | Validator.js | Email & input validation |
| **Security** | bcrypt | Password hashing (salt rounds: 10) |

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Patient App   │     │   Admin Panel    │     │  Doctor Portal  │
│  (React + Vite) │     │  (React + Vite)  │     │  (Admin Panel)  │
│   Port: 5173    │     │   Port: 5174     │     │   Port: 5174    │
└────────┬────────┘     └────────┬─────────┘     └────────┬────────┘
         │                       │                         │
         └───────────┬───────────┴─────────────────────────┘
                     │ HTTP REST API
              ┌──────▼──────┐
              │   Express   │
              │   Server    │
              │  Port: 4000 │
              └──────┬──────┘
                     │
         ┌───────────┼───────────┐
         ▼           ▼           ▼
   ┌──────────┐ ┌──────────┐ ┌──────────┐
   │ MongoDB  │ │Cloudinary│ │ Razorpay │
   │  Atlas   │ │  (Media) │ │(Payments)│
   └──────────┘ └──────────┘ └──────────┘
```

---

## 🔑 Key Features

### 👤 Patient Portal

- **Account Management** — Register, login, update profile with photo upload
- **Doctor Discovery** — Browse all doctors, filter by 6 specialties
- **Smart Booking** — Select date & time slots with real-time availability
- **Online Payments** — Pay via Razorpay with order verification
- **Appointment Tracking** — View, manage, and cancel bookings

### 🩺 Doctor Portal

- **Secure Login** — JWT-authenticated with Bearer token support
- **Appointment Management** — View, complete, or cancel patient appointments
- **Earnings Dashboard** — Track total revenue, patient count, and booking stats
- **Profile Control** — Update fees, address, bio, and availability toggle

### 🛡️ Admin Panel

- **Analytics Dashboard** — Real-time stats (doctors, appointments, patients, latest bookings)
- **Doctor Management** — Add doctors with full profiles and Cloudinary image upload
- **Appointment Oversight** — View all bookings, cancel when necessary
- **Availability Control** — Toggle any doctor's availability status

---

## 📡 API Endpoints

### Admin Routes — `/api/admin`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/login` | ✗ | Admin login |
| `POST` | `/add-doctor` | ✓ | Add a new doctor (with image upload) |
| `GET` | `/all-doctors` | ✓ | Get all doctors |
| `POST` | `/change-availability` | ✓ | Toggle doctor availability |
| `GET` | `/appointments` | ✓ | Get all appointments |
| `POST` | `/cancel-appointment` | ✓ | Cancel an appointment |
| `GET` | `/dashboard` | ✓ | Get dashboard analytics |

### Doctor Routes — `/api/doctor`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/login` | ✗ | Doctor login |
| `GET` | `/list` | ✗ | List all doctors (public) |
| `GET` | `/appointments` | ✓ | Get doctor's appointments |
| `POST` | `/cancel-appointment` | ✓ | Cancel an appointment |
| `POST` | `/complete-appointment` | ✓ | Mark appointment as done |
| `GET` | `/dashboard` | ✓ | Doctor dashboard data |
| `GET` | `/profile` | ✓ | Get doctor profile |
| `POST` | `/update-profile` | ✓ | Update doctor profile |
| `POST` | `/change-availability` | ✓ | Toggle availability |

### User Routes — `/api/user`

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/register` | ✗ | Register new user |
| `POST` | `/login` | ✗ | User login |
| `GET` | `/get-profile` | ✓ | Get user profile |
| `POST` | `/update-profile` | ✓ | Update profile (with image) |
| `POST` | `/book-appointment` | ✓ | Book an appointment |
| `GET` | `/appointments` | ✓ | List user's appointments |
| `POST` | `/cancel-appointment` | ✓ | Cancel an appointment |
| `POST` | `/payment-razorpay` | ✓ | Create Razorpay order |
| `POST` | `/verifyRazorpay` | ✓ | Verify Razorpay payment |

---

## 🚀 Project Setup

### Prerequisites

- **Node.js** v18+ and **npm**
- **MongoDB Atlas** account ([cloud.mongodb.com](https://cloud.mongodb.com))
- **Cloudinary** account ([cloudinary.com](https://cloudinary.com))
- **Razorpay** account ([razorpay.com](https://razorpay.com))

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Appointy.git
cd Appointy
```

### 2. Install Dependencies

```bash
# Backend
cd backend
npm install

# Frontend (Patient Portal)
cd ../frontend
npm install

# Admin Panel
cd ../admin
npm install
```

### 3. Configure Environment Variables

Create `.env` files in three directories (see [Environment Variables](#-environment-variables) section below).

### 4. Start the Application

Open **three terminals** and run:

```bash
# Terminal 1 — Backend API (Port 4000)
cd backend
npm run server

# Terminal 2 — Frontend (Port 5173)
cd frontend
npm run dev

# Terminal 3 — Admin Panel (Port 5174)
cd admin
npm run dev
```

### 5. Access the Application

| Portal | URL |
|--------|-----|
| 🌐 Patient App | [http://localhost:5173](http://localhost:5173) |
| 🛡️ Admin Panel | [http://localhost:5174](http://localhost:5174) |
| ⚙️ API Health Check | [http://localhost:4000](http://localhost:4000) |

---

## 🔐 Environment Variables

### `backend/.env`

```env
PORT=4000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/appointy
JWT_SECRET=your_jwt_secret_key
ADMIN_EMAIL=admin@appointy.com
ADMIN_PASSWORD=Admin@1234
CLOUDINARY_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET_KEY=your_api_secret
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxxxx
RAZORPAY_KEY_SECRET=your_razorpay_secret
CURRENCY=INR
```

### `frontend/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxxxx
```

### `admin/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_CURRENCY=₹
```

> ⚠️ **Important**: Never commit `.env` files to version control. They are already included in `.gitignore`.

---

## 📁 Folder Structure

```
Appointy/
├── backend/                    # Express.js API Server
│   ├── config/
│   │   ├── cloudinary.js       # Cloudinary SDK setup
│   │   └── mongodb.js          # Mongoose connection
│   ├── controllers/
│   │   ├── adminController.js  # Admin business logic
│   │   ├── doctorController.js # Doctor business logic
│   │   └── userController.js   # User business logic
│   ├── middlewares/
│   │   ├── authAdmin.js        # Admin JWT verification
│   │   ├── authDoctor.js       # Doctor JWT verification
│   │   ├── authUser.js         # User JWT verification
│   │   └── multer.js           # File upload handling
│   ├── models/
│   │   ├── appointmentModel.js # Appointment schema
│   │   ├── doctorModel.js      # Doctor schema
│   │   └── userModel.js        # User schema
│   ├── routes/
│   │   ├── adminRoute.js       # /api/admin routes
│   │   ├── doctorRoute.js      # /api/doctor routes
│   │   └── userRoute.js        # /api/user routes
│   ├── server.js               # Entry point
│   └── package.json
│
├── frontend/                   # Patient-Facing React App
│   ├── src/
│   │   ├── assets/             # Images, icons, static data
│   │   ├── components/         # Reusable UI components
│   │   ├── context/            # React Context (AppContext)
│   │   ├── pages/              # Route pages
│   │   ├── App.jsx             # App router
│   │   └── main.jsx            # Entry point
│   ├── vite.config.js
│   └── package.json
│
├── admin/                      # Admin & Doctor Panel
│   ├── src/
│   │   ├── assets/             # Admin-specific assets
│   │   ├── components/         # Sidebar, Navbar
│   │   ├── context/            # Admin, Doctor, App contexts
│   │   ├── pages/
│   │   │   ├── Admin/          # Dashboard, AddDoctor, DoctorsList
│   │   │   └── Doctor/        # DoctorDashboard, DoctorProfile
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── vite.config.js
│   └── package.json
│
└── README.md
```

---






## 📄 License

This project is open source and available under the [ISC License](LICENSE).

---

<p align="center">
  Built with ❤️ using the MERN Stack
</p>
