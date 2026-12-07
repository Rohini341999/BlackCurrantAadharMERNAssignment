# BlackCurrant Aadhaar — MERN Assignment

![MERN](https://img.shields.io/badge/stack-MERN-green)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Express](https://img.shields.io/badge/Express-4-000000)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)
![Ant Design](https://img.shields.io/badge/UI-Ant%20Design-0170FE)

A MERN-stack assignment that simulates an Aadhaar-style identity workflow: users create
an identity record, log in, and an admin can view the submitted records. Built with
React 18 + Ant Design on the frontend and Express + MongoDB on the backend.

> **Educational simulation only.** This is not connected to India's Aadhaar system and
> must not be used with real identity data.

---

## Features

- Aadhaar-style record creation with name, phone, email, address, state, and password.
- Random 12-digit identifier generated on the server.
- Password hashing with **bcrypt**.
- User login with JWT issuance.
- Separate admin login and a table of all created records.
- React Router pages and Ant Design forms/tables.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, Ant Design 4, Axios, React Router 5 |
| Backend | Node.js, Express 4, Mongoose 6, bcrypt, jsonwebtoken, CORS |
| Database | MongoDB Atlas |

## Repository layout

```
BlackCurrantMERNAadharAssignment/
├── backend/
│   ├── index.js               # Express API
│   ├── models/                # Mongoose schemas
│   └── package.json
├── frontend_react/
│   ├── src/components/        # Login, AdminLogin, Creation, Display
│   └── package.json
└── Full_Stack_Assignment.pdf  # assignment brief
```

## API

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/aadharCreation` | Create a record |
| POST | `/userLogin` | User login, returns a JWT |
| POST | `/adminLogin` | Admin login |
| GET | `/displayAadharList` | List all records |

## Run it

**Backend**

```bash
cd BlackCurrantMERNAadharAssignment/backend
npm install
# replace the hardcoded Mongo URI with your own connection string
node index.js          # http://localhost:3001
```

**Frontend**

```bash
cd BlackCurrantMERNAadharAssignment/frontend_react
npm install
npm start              # http://localhost:3000
```

## Security notes

This was a learning assignment and the original code contains several issues that must
be fixed before any real deployment:

- A MongoDB Atlas connection string is hardcoded in `backend/index.js`.
- Admin credentials and the JWT secret are hardcoded.
- The JWT payload includes the password hash.
- Validation and rate limiting are missing.

Move secrets to environment variables, rotate the database user, and use a proper auth
flow before sharing a live demo.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
