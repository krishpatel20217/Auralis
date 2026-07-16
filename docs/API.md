# 📚 API Documentation

## Authentication

### Register User

**POST**

```
/api/auth/register
```

#### Request

```json
{
    "username": "krish",
    "email": "krish@example.com",
    "password": "password123"
}
```

#### Response

```json
{
    "success": true,
    "message": "User registered successfully"
}
```

---

### Login

POST

```
/api/auth/login
```

---

### Logout

GET

```
/api/auth/logout
```

---

## Artist Routes

- Create Artist Profile
- Upload Music
- Create Album
- Delete Music
- Update Album

---

## Listener Routes

- Browse Songs
- Browse Albums
- Play Music
- Create Playlist
- Like Songs

---

## Playlist Routes

- Create Playlist
- Update Playlist
- Delete Playlist

---

## Album Routes

- Create Album
- Get Albums
- Delete Album

---

## Music Routes

- Upload Music
- Get Music
- Delete Music