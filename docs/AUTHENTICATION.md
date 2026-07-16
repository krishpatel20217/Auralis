# 🔐 Authentication Flow

Authentication is implemented using JSON Web Tokens (JWT).

```
User Login

↓

Validate Credentials

↓

Generate JWT

↓

Store JWT in HTTP-only Cookie

↓

Browser sends Cookie automatically

↓

Authentication Middleware

↓

Protected Route
```

---

## Protected Routes

Only authenticated users can access:

- Upload Music
- Create Album
- Delete Music
- Create Playlist

---

## Role Based Authorization

### Listener

- Browse Music
- Play Songs
- Create Playlist

### Artist

- Upload Music
- Create Albums
- Manage Songs