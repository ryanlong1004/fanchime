# 🎤 Live Music Request App

## 👥 Use Case

- A solo performer or band has a catalog of songs they can perform.
- The audience at a live venue can scan a QR code to access the app.
- They can browse/search songs and request them.
- The performer sees requests in real time.
- Optional: Users can vote on requests or tip the performer.

---

## 🧱 Core Features

### 1. Performer Dashboard

- Upload/manage song catalog.
- Mark songs as unavailable.
- View incoming requests in real time.
- See trending or top-voted requests.
- Start/stop a live session.

### 2. Audience Interface

- Browse songs by genre, decade, or popularity.
- Search by title or artist.
- Submit a song request.
- Optional: Add a dedication or message.
- Optional: Vote on existing requests.
- Optional: Tip the performer via Stripe/Venmo.

---

## 🛠️ Technical Stack

### Frontend

- Vue.js or React Progressive Web App (PWA)
- QR code redirects to current live session
- Mobile-first design

### Backend

- FastAPI / Node.js / Go for API layer
- PostgreSQL for relational data (songs, performers, requests)
- Redis or Firebase for real-time WebSocket updates

### Optional Integrations

- Stripe / Venmo / PayPal for tipping
- Spotify/Apple Music for song previews
- Notification or toast system for feedback

---

## 🗂️ Data Models

```sql
Performers (
  id UUID,
  name TEXT,
  venue TEXT,
  is_live BOOLEAN
)

Songs (
  id UUID,
  performer_id UUID,
  title TEXT,
  artist TEXT,
  genre TEXT,
  decade TEXT,
  is_available BOOLEAN,
  popularity_score INT
)

Requests (
  id UUID,
  song_id UUID,
  session_id UUID,
  requester_name TEXT,
  message TEXT,
  tip_amount DECIMAL,
  created_at TIMESTAMP
)

Sessions (
  id UUID,
  performer_id UUID,
  start_time TIMESTAMP,
  is_active BOOLEAN
)
```
