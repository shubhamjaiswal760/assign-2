# MERN Authentication System

A complete authentication system with user registration, login, password hashing, and JWT tokens.

---

## Setup

### Backend

```bash
cd backend
npm install
npm run dev
```

Server runs on `http://localhost:5000`

**Configure `.env`:**

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/mern-auth
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000
```

### Frontend

```bash
cd frontend
npm install
npm start
```

App opens at `http://localhost:3000`

**Configure `.env`:**

```env
REACT_APP_API_URL=http://localhost:5000/api
```

### MongoDB

- **Local:** Run `mongod`
- **Cloud:** Use MongoDB Atlas connection string

---

## Routes

### API Endpoints (Backend)

**Public Routes (No Auth Required):**

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

**Protected Routes (Token Required):**

- `GET /api/auth/me` - Get current user
- `GET /api/auth/logout` - Logout user

### Web Routes (Frontend)

**Public Pages:**

- `/` - Home page
- `/register` - Registration form
- `/login` - Login form

**Protected Pages:**

- `/dashboard` - User dashboard (requires login)

---

## Dependencies

### Backend

```json
{
  "express": "^4.18.2",
  "mongoose": "^7.0.0",
  "bcryptjs": "^2.4.3",
  "jsonwebtoken": "^9.0.0",
  "cors": "^2.8.5",
  "dotenv": "^16.0.3",
  "nodemon": "^2.0.22"
}
```

### Frontend

```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.10.0",
  "axios": "^1.3.0",
  "tailwindcss": "^3.2.7"
}
```

**Version:** 1.0.0 | **Status:** Ready to Use
