
# 🎧 Auralis

![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Framework-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

**Auralis** is a role-based music streaming backend built with **Node.js**, **Express.js**, and **MongoDB**. It provides separate experiences for **Listeners** and **Artists**, secured using **cookie-based JWT authentication** and **Role-Based Access Control (RBAC)**.

> 🚧 **Current Status:** This repository contains the complete backend API. The frontend client is under development and will consume the same REST API.

---

# ✨ Features

- 🔐 Cookie-based JWT Authentication
- 👥 Role-Based Access Control (Listener & Artist)
- 🎵 Upload and manage music
- 💿 Album creation and management
- ☁️ ImageKit cloud storage integration
- 📦 MongoDB with Mongoose relationships
- 🍪 Secure authentication using cookies
- 📁 RESTful API architecture
- ⚡ Modular Express project structure

---

# 📚 Documentation

Additional documentation is available in the **docs/** directory.

| Document | Purpose |
|----------|---------|
| `API.md` | Complete API documentation |
| `ARCHITECTURE.md` | Project architecture |
| `AUTHENTICATION.md` | JWT authentication & RBAC |
| `DATABASE_SCHEMA.md` | MongoDB schema |
| `POSTMAN.md` | API testing guide |
| `CONTRIBUTING.md` | Contribution guide |
| `CHANGELOG.md` | Version history |

---

# 🏗️ Project Architecture

```text
                Client
                   │
                   ▼
           Express Router
                   │
                   ▼
     JWT Authentication Middleware
                   │
                   ▼
            Route Controllers
                   │
                   ▼
             Service Layer
           ┌────────┴────────┐
           ▼                 ▼
       MongoDB          ImageKit
```

---

# 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Authentication | JWT |
| Authorization | RBAC |
| Password Hashing | bcryptjs |
| Upload | Multer |
| Cloud Storage | ImageKit |
| Cookies | cookie-parser |

---

# 📂 Folder Structure

```text
Auralis/
│
├── docs/
│   ├── API.md
│   ├── ARCHITECTURE.md
│   ├── AUTHENTICATION.md
│   ├── DATABASE_SCHEMA.md
│   ├── POSTMAN.md
│   ├── CONTRIBUTING.md
│   └── CHANGELOG.md
│
├── src/
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── app.js
│
├── server.js
├── package.json
├── .env.example
└── README.md
```

---

# 👤 Roles & Permissions

| Feature | Listener | Artist |
|---------|:-------:|:------:|
| Register/Login | ✅ | ✅ |
| Browse Music | ✅ | ✅ |
| Browse Albums | ✅ | ✅ |
| Upload Music | ❌ | ✅ |
| Create Album | ❌ | ✅ |

---

# 🔐 Authentication

Authentication uses **JWT stored in HTTP-only cookies**.

Flow:

```text
Register/Login
      │
      ▼
Generate JWT
      │
      ▼
Store Cookie
      │
      ▼
Authentication Middleware
      │
      ▼
Protected Routes
```

See **docs/AUTHENTICATION.md** for complete details.

---

# 🗄️ Database

Collections:

- Users
- Music
- Albums

Relationships are documented in **docs/DATABASE_SCHEMA.md**.

---

# 📡 API Overview

| Module | Description |
|--------|-------------|
| Authentication | Register, Login, Logout |
| Music | Upload & Browse Music |
| Album | Create & Browse Albums |

Complete endpoint documentation is available in **docs/API.md**.

---

# ⚙️ Environment Variables

Create a `.env` file using `.env.example`.

```env
PORT=3000

MONGO_URI=

JWT_SECRET=

IMAGEKIT_PUBLIC_KEY=

IMAGEKIT_PRIVATE_KEY=

IMAGEKIT_URL_ENDPOINT=
```

---

# 🚀 Installation

```bash
git clone https://github.com/krishpatel20217/Auralis.git

cd Auralis

npm install
```

Create your `.env` file.

Run the server:

```bash
npm start
```

or

```bash
node server.js
```

---

# 🧩 Current Limitations

- Frontend is under development.
- No refresh token implementation.
- No centralized error handler.
- No request validation library.
- No Swagger/OpenAPI documentation.
- No automated tests.

---

# 🚀 Future Improvements

- React frontend
- Playlist management
- Search
- Recommendations
- Recently Played
- Queue system
- Refresh tokens
- Swagger/OpenAPI
- Docker support
- CI/CD pipeline
- Unit & Integration tests

---


# 🤝 Contributing

Please read **docs/CONTRIBUTING.md** before submitting a pull request.

---

# 📄 License

Licensed under the **MIT License**.

---

# 👨‍💻 Author

**Krish Patel**

If you found this project useful, consider giving it a ⭐.
