<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,60:3B1F7A,100:8B5CF6&height=190&section=header&text=Lost%20%26%20Found%20System&fontSize=42&fontColor=E6EDF7&fontAlignY=38&desc=React%20%C2%B7%20TypeScript%20%C2%B7%20Flask%20%C2%B7%20MySQL%20%C2%B7%20Image%20Matching&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Lost & Found System"/>

</div>

# Lost & Found Management System

A full-stack web application that helps users report, search, filter, and recover lost or found items — combining a **React + TypeScript** frontend with a **Flask + MySQL** backend and AI-assisted image similarity matching.

![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Flask](https://img.shields.io/badge/Backend-Flask-000000?style=flat-square&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## Features

- **User Authentication:** Secure sign-up and login flow for managing reported items.
- **Report Lost & Found Items:** Upload item details, category, location, and reference images.
- **Search & Filtering:** Quickly browse and narrow down lost and found listings.
- **AI-Based Image Matching:** Compares uploaded item images to surface likely matches.
- **Responsive UI:** Built with **Shadcn UI** (Radix UI primitives), **Tailwind CSS**, and **TanStack Query**.

---

## Project Structure

```text
Lost_and_found/
├── backend/
│   ├── app.py               # Flask API server entry point
│   ├── app/                 # Application routes, models & matching modules
│   └── check.py             # Backend utility check script
├── src/
│   ├── components/          # Reusable UI & Shadcn components
│   ├── pages/               # Application pages
│   ├── hooks/               # Custom React hooks
│   ├── lib/ & utils/        # Helpers & API utilities
│   ├── App.tsx              # Root component & routing
│   └── main.tsx             # Vite entry point
├── package.json             # Frontend & concurrent dev scripts
└── tailwind.config.ts       # Tailwind CSS configuration
```

---

## Getting Started

### Prerequisites
- Node.js 18+ (or Bun)
- Python 3.10+
- MySQL Server

### Installation & Run

```bash
# 1. Clone the repository
git clone https://github.com/Methun-21/Lost_and_found.git
cd Lost_and_found

# 2. Install frontend dependencies
npm install

# 3. Install backend Python dependencies
# (e.g., Flask, mysql-connector-python, image matching libraries)
pip install flask flask-cors mysql-connector-python

# 4. Run both backend and frontend concurrently
npm run dev
```

You can also start them separately:
```bash
npm run server    # Starts backend/app.py
npm run client    # Starts Vite dev server
```

---

## Tech Stack

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, Shadcn UI (Radix UI), TanStack Query, Axios
- **Backend:** Python, Flask
- **Database:** MySQL
- **AI Module:** Image similarity matching

---

## Author

**Methunraj A** — [GitHub](https://github.com/Methun-21) · [LinkedIn](https://www.linkedin.com/in/methunraj-a-6a5aa932a/)
