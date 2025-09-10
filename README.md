# -Cleaning-Pest-Control-App
 Cleaning &amp; Pest Control App his deliverable provides a full React Native starter project structure for the on-demand cleaning and pest control app. It includes navigation, authentication flow, booking flow, job management for workers, and placeholders for API integration
Repository Structure

cleaning-pest-app/
├── frontend/   (React Native Expo app)
│   └── ...     (all the files from your starter)
├── backend/    (Node.js + Express server)
│   └── ...     (routes, db, schema, etc.)
└── README.md   (project overview, setup steps)

Steps to Create & Push to GitHub
1-	On your computer:
bash
mkdir cleaning-pest-app
cd cleaning-pest-app
2-	Add frontend (React Native) and backend (Express) folders:
3-	Copy the code I generated into these folders.
4-	Or run expo init frontend and npm init -y inside backend before pasting files
3- Initialize Git:
git init
git add .
git commit -m "Initial commit - Cleaning & Pest Control App (frontend + backend)"

5-	Create a new GitHub repo at 👉 https://github.com/new
Name it cleaning-pest-app.
6-	Link your local repo to GitHub:
git remote add origin https://github.com/YOUR_USERNAME/cleaning-pest-app.git
git branch -M main
git push -u origin main



README.md

# 🧹 Cleaning & Pest Control App

An on-demand **cleaning and pest control service platform** — like Careem/Uber but for cleaners and pest control technicians.  
This repository contains:

- `frontend/` → React Native (Expo) app for **customers** and **workers**
- `backend/` → Node.js + Express server with **Postgres + JWT auth + Stripe payments**

---

## ✨ Features
- Customer booking flow (cleaning or pest control)
- Worker job feed & acceptance
- Secure JWT authentication
- Payments integration (Stripe stub)
- PostgreSQL database schema

---

## 📂 Project Structure

cleaning-pest-app/
├── frontend/ # React Native Expo app
├── backend/ # Node.js Express API
└── README.md # Setup guide




yaml

---

## 🖥 Frontend (React Native with Expo)

### 1. Install dependencies
```bash
cd frontend
npm install

2. Start Expo
npx expo start

•  Run on iOS/Android emulator or scan QR with Expo Go app.
•  Default API base URL is set in src/api/client.js → update if backend runs elsewhere.

Backend (Node.js + Express)

Bash
cd backend
npm install

2 Configure environment
Create .env file in backend/:
Evn
PORT=3000
DATABASE_URL=postgres://postgres:password@localhost:5432/cleanpest
JWT_SECRET=replace_with_a_strong_secret
STRIPE_SECRET_KEY=sk_test_yourkey

3 Setup database
Make sure Postgres is running, then:
Bash
psql -d cleanpest -f db/schema.sql

4 Start server
Bash
npm run dev
The backend runs on http://localhost:3000/api

API Endpoints (shortlist)
Auth
•	POST /api/auth/signup
•	POST /api/auth/login
Bookings
•	POST /api/bookings/create (customer)
•	GET /api/bookings/mine
Workers
•	GET /api/workers/available
•	POST /api/workers/:id/accept
Payments
•	POST /api/payments/create-payment-intent
Development Workflow
•	Run backend: cd backend && npm run dev
•	Run frontend: cd frontend && npx expo start
•	Test booking flow:
1.	Signup/login as customer → create booking
2.	Signup/login as worker → view/accept booking
3.	Complete payment flow with Stripe test key
Next Steps
•	✅ OTP phone login (Twilio / Firebase Auth)
•	✅ Maps & live location (Google Maps / Mapbox)
•	✅ Push notifications (Firebase Cloud Messaging)
•	✅ Admin dashboard for job/worker management
•	✅ Production deployment (Heroku/Render for backend, EAS for Expo)
License
MIT — free to use, modify, and deploy.
Yaml

---
Would you like me to also include a **seed SQL script** with sample users (customer + worker) and demo jobs, so you can test the booking flow immediately after setup?

