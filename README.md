# 🗳️ Voting System API

A backend voting system built using Node.js and MongoDB that allows users to securely vote while enforcing role-based access control and one-vote-per-user policy.

---

## 🚀 Features

* 🔐 JWT-based authentication
* 👥 Role-based access (Admin & Voter)
* 🗳️ One user can vote only once
* 📊 CRUD operations for candidates
* 🛡️ Secure API endpoints
* ⚙️ RESTful architecture

---

## 🛠️ Tech Stack

**Backend:**

* Node.js
* Express.js

**Database:**

* MongoDB

**Authentication:**

* JSON Web Tokens (JWT)

---

## 📂 Project Structure

```id="z9l3tq"
Voting-App/
│── models/         # Database schemas
|     |--candidate.js
|     |--user.js      
│── Routes/        # API route definitions
|      |--candidateRoutes.js
|      |--userRoutes.js
|--.env
|--.gitignore      
│── db.js          # Database connection
│── jwt.js         # JSONWebToken setup
│── server.js      # Entry point
│── package.json   # Dependencies and scripts
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash id="j2k91a"
git clone https://github.com/your-username/voting-system-api.git
cd voting-system-api
```

### 2. Install dependencies

```bash id="p8w1yt"
npm install
```

### 3. Environment Variables

Create a `.env` file:

```env id="b3n7wx"
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

---

## ▶️ Running the Server

```bash id="5r0g2n"
npm start
```

Server runs on:

```id="c1q8me"
http://localhost:5000
```

---

## 🔑 API Overview

### 🧑‍💼 Authentication

* Register/Login user
* JWT token generation

### 🗳️ Voting

* Vote for a candidate (only once per user)

### 👤 Candidate Management (Admin Only)

* Add candidate
* Update candidate details
* Delete candidate
* View candidates

---

## 🔐 Role-Based Access

* **Admin:**

  * Can add, update, and delete candidates
  * Cannot vote

* **Voter:**

  * Can vote only once
  * Cannot modify candidate data

---

## 💡 How It Works

* Users authenticate and receive a JWT token
* Middleware verifies token and role
* Voting endpoint checks if the user has already voted
* Admin endpoints are protected and restricted
* All data is stored and managed using MongoDB

---

## 📌 Future Improvements

* Rate limiting for API security
* Email verification
* Voting deadline system
* Real-time vote count updates
* Admin dashboard (frontend)

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first.

---

## 📄 License

MIT License
