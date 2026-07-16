# 📦 Database Schema

## User

| Field | Type |
|--------|------|
| username | String |
| email | String |
| password | String |
| role | Listener / Artist |

---

## Artist

| Field | Type |
|--------|------|
| user | ObjectId |
| albums | ObjectId[] |
| musics | ObjectId[] |

---

## Album

| Field | Type |
|--------|------|
| title | String |
| artist | ObjectId |
| musics | ObjectId[] |

---

## Music

| Field | Type |
|--------|------|
| title | String |
| audio | String |
| thumbnail | String |
| album | ObjectId |
| artist | ObjectId |

---

## Playlist

| Field | Type |
|--------|------|
| title | String |
| owner | ObjectId |
| musics | ObjectId[] |

---

## Relationship

```
User

│

├──────────── Artist

│

├──────────── Playlist

│

└──────────── Album

                  │

                  ▼

               Music
```