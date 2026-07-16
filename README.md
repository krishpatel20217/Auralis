# 🎧 Auralis

**Auralis** is a full-stack, role-based music streaming platform built with **Node.js**, **Express**, and **MongoDB** on the backend. It powers two distinct experiences on top of the same API — **Listeners** who stream songs and browse albums, and **Artists** who publish songs and curate albums — secured end-to-end with cookie-based JWT authentication.

> 🚧 **This repo currently contains the backend/API.** The backend was built and shipped first to nail down the data model and auth system; the frontend client is in progress and will consume this same API.

---

## 📌 Project Focus

This backend was built primarily to practice:
- Cookie-based JWT authentication
- Role-Based Access Control (RBAC) using custom middleware
- File uploads (in-memory via Multer → cloud storage via ImageKit)
- Mongoose relationships (referencing users, songs, and albums)

---

## 🧱 Tech Stack

| Layer            | Technology |
|------------------|------------|
| Runtime          | Node.js |
| Framework        | Express.js |
| Database         | MongoDB + Mongoose |
| Authentication   | JSON Web Tokens (JWT) |
| Password Hashing | bcryptjs |
| File Upload      | Multer (memory storage) |
| Cloud Storage    | ImageKit |
| Cookies          | cookie-parser |

---

## 📁 Folder Structure (Backend)

```
auralis/
├── backend/                            👈 you are here (frontend/ coming soon)
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── auth.controller.js      # Register, login, logout logic
│   │   │   └── music.controller.js     # Song & album CRUD logic
│   │   ├── db/
│   │   │   └── db.js                   # MongoDB connection
│   │   ├── middlewares/
│   │   │   └── auth.middleware.js      # authUser & authArtist guards
│   │   ├── models/
│   │   │   ├── user.model.js           # User schema (role: user/artist)
│   │   │   ├── music.model.js          # Song schema
│   │   │   └── album.model.js          # Album schema
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   └── music.routes.js
│   │   ├── services/
│   │   │   └── storage.service.js      # ImageKit upload logic
│   │   └── app.js                      # Express app config
│   ├── server.js                       # Entry point
│   ├── .env
│   └── package.json
└── frontend/                            # (to be added)
```

---

## 👤 Roles & Permissions

| Action                  | Listener (`user`) | Artist |
|--------------------------|:----:|:------:|
| Register / Login / Logout | ✅ | ✅ |
| Listen to songs (`GET /api/music`) | ✅ | ✅ |
| View albums | ✅ | ✅ |
| Upload a song (`POST /api/music/upload`) | ❌ | ✅ |
| Create an album (`POST /api/music/album`) | ❌ | ✅ |

Every account defaults to the `user` (listener) role unless `role: "artist"` is explicitly passed during registration.

---

## 🔐 Authentication Flow

1. **Register** (`POST /api/auth/register`)
   - Checks if `username` or `email` already exists.
   - Hashes password with `bcrypt` (salt rounds: 10).
   - Creates the user in MongoDB.
   - Signs a JWT containing `{ id, role }`.
   - Sends the token back as an **HTTP cookie** (`res.cookie("token", token)`).

2. **Login** (`POST /api/auth/login`)
   - Finds user by `username` or `email`.
   - Compares password using `bcrypt.compare`.
   - Issues a fresh JWT cookie on success.

3. **Logout** (`POST /api/auth/logout`)
   - Clears the `token` cookie.

### Middleware Guards (`auth.middleware.js`)
- **`authUser`** — allows both `user` and `artist` roles (basically "must be logged in").
- **`authArtist`** — only allows `role === "artist"`.
- Both read the JWT from `req.cookies.token`, verify it with `jwt.verify`, and attach the decoded payload to `req.user`.

---

## 🎧 Music & Album Logic

### `createMusic` (Artist only)
- Accepts a file via `multipart/form-data` (Multer, in-memory buffer).
- Converts the buffer to base64 and uploads it to **ImageKit**.
- Stores the returned CDN URL (`uri`) + `title` + `artist` (from `req.user.id`) in MongoDB.

### `createAlbum` (Artist only)
- Accepts `title` and an array of `musics` (song ObjectIds).
- Links the album to the creating artist.

### `getAllMusics` / `getAllAlbums` (Any authenticated user)
- Populates the `artist` field (username/email) so the frontend doesn't need a separate lookup.

### `getAlbumById`
- Populates both `artist` and `musics` for a full album detail view.

---

## 🗂️ Data Models

**User**
```js
{ username: String (unique), email: String (unique), password: String (hashed), role: "user" | "artist" }
```

**Music**
```js
{ uri: String, title: String, artist: ObjectId → User }
```

**Album**
```js
{ title: String, musics: [ObjectId → Music], artist: ObjectId → User }
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/auth/register` | Public | Register a new user/artist |
| POST | `/api/auth/login` | Public | Login and receive token cookie |
| POST | `/api/auth/logout` | Public | Clear the auth cookie |

### Music
| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/music/upload` | Artist | Upload a new song (multipart file) |
| POST | `/api/music/album` | Artist | Create a new album |
| GET | `/api/music` | User/Artist | Get all songs |
| GET | `/api/music/album` | User/Artist | Get all albums |
| GET | `/api/music/album/:albumId` | User/Artist | Get a single album with songs |

---

## ⚙️ Environment Variables

Create a `.env` file in the root:

```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
PORT=3000
```

---

## 🚀 Getting Started (Backend)

```bash
# from the repo root
cd backend

# install dependencies
npm install

# run the server
node server.js
```

Make sure MongoDB is running/accessible and `.env` is configured before starting. A `frontend/` client will be added in a future update, consuming the endpoints documented below.

---

## 🧩 Known Limitations / Roadmap

Documenting these shows growth over time — good candidates for a v2:

- **Frontend not yet integrated** — the client (React/Next, TBD) is next up and will consume this API directly.
- **No input validation** — request bodies aren't validated (e.g., with `zod`/`express-validator`) before hitting the DB.
- **No centralized error handling** — controllers don't use `try/catch`; an unhandled rejection (e.g., bad DB connection) will crash a route instead of returning a clean error response.
- **JWT has no expiry** — tokens are signed without `expiresIn`, so they're valid forever until the secret changes.
- **Cookies aren't hardened** — `res.cookie("token", token)` isn't set with `httpOnly`, `secure`, or `sameSite` flags, which matters once this goes to production/HTTPS.
- **No refresh token strategy** — only a single long-lived access token.
- **No song ownership checks** — nothing currently stops an artist from adding another artist's song into their own album, since `musics` is just an array of IDs from the request body.
- **Password not excluded in queries** — `userModel.findOne` calls don't use `.select("-password")`, though it's not currently returned in responses since fields are manually picked.

---

## 📄 License

MIT — feel free to fork and extend Auralis.
