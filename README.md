# IPT-2026 Full Stack Project

A full-stack web application built with **Angular** (frontend) and **Node.js/TypeScript** (backend), featuring user authentication, role-based access control, and account management.


## Live demo

**https://neoylaya.github.io/ipt-2026/**

The demo runs the Angular frontend with its built-in fake backend, so no server is needed and all data stays in your browser. The first account you register becomes an **Admin**; register a second one to see the regular **User** view. Verification and reset "emails" appear on screen.

It is rebuilt automatically by `.github/workflows/deploy-demo.yml` on every push to `master` that touches `frontend/`.

---

## Project Structure
ipt-2026/
├── frontend/   # Angular 21 client-side application
├── backend/    # Node.js + TypeScript REST API
└── README.md
---

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm
- Angular CLI

---

## Frontend Setup

```bash
cd frontend
npm install
ng serve
```

Open your browser and go to `http://localhost:4200/`

---

## Backend Setup

```bash
cd backend
npm install
npm run dev
```

---

## Features

- User registration and login
- JWT-based authentication
- Role-based access control (Admin / User)
- Email verification and password reset
- Admin dashboard for account management
- Profile management

---

## Tech Stack

| Layer     | Technology              |
|-----------|-------------------------|
| Frontend  | Angular 21, TypeScript  |
| Backend   | Node.js, TypeScript     |
| Auth      | JWT, Refresh Tokens     |
| Docs      | Swagger / OpenAPI       |