# OLDOON — Study Loud 🟢
### Full-Stack Backend — Deployment Guide

---

## What's included

| Feature | Implementation |
|---|---|
| **User Auth** | JWT (30-day tokens), bcrypt password hashing |
| **Profiles** | Level, course, year, bio, tags, avatar |
| **Study Buddies** | Filter by level/course, connect requests, accept/reject |
| **Direct Messaging** | Real-time via Socket.IO, read receipts, conversation list |
| **Vibe Rooms** | Live room list with occupant counts, room chat |
| **Video Calls** | WebRTC peer-to-peer (STUN via Google), multi-participant |
| **Syllabus Progress** | Per-user topic tracking, synced to DB |
| **Mock Test Results** | Score history saved per user |
| **Notifications** | Real-time push for connection requests, DMs |
| **Rate Limiting** | 200 req / 15min per IP on all API routes |
| **Database** | JSON file DB (lowdb) — zero setup, swap to MongoDB/Postgres easily |

---

## Project Structure
```
oldoon/
├── server.js              ← Express + Socket.IO backend
├── .env                   ← Config (JWT secret, port)
├── package.json
├── data/
│   └── db.json            ← Auto-created database file
└── client/
    └── public/
        └── index.html     ← Your frontend (with backend integration)
```

---

## Run Locally

```bash
npm install
node server.js
# → http://localhost:3000
```

---

## Deploy to Railway (easiest, free tier)

1. Create account at https://railway.app
2. New Project → Deploy from GitHub (or drag-and-drop folder)
3. Set environment variable: `JWT_SECRET=your-long-random-secret`
4. Railway auto-detects Node.js and runs `npm start`
5. Get a public URL like `https://oldoon-production.up.railway.app`

---

## Deploy to Render (free tier)

1. Push code to GitHub
2. https://render.com → New Web Service → Connect repo
3. Build command: `npm install`
4. Start command: `node server.js`
5. Add env var: `JWT_SECRET=your-secret`

---

## Deploy to VPS (DigitalOcean / AWS / Hetzner)

```bash
# On your server:
git clone <your-repo> && cd oldoon
npm install
# Install PM2 for process management
npm install -g pm2
pm2 start server.js --name oldoon
pm2 save && pm2 startup

# Set up nginx reverse proxy → port 3000
# Add SSL with: certbot --nginx
```

---

## API Reference

### Auth
```
POST /api/auth/register   { name, email, password }
POST /api/auth/login      { email, password }
GET  /api/auth/me         (Bearer token required)
```

### Profile
```
GET   /api/profile/:userId
PATCH /api/profile        { name, bio, level, course, year, tags, avatar }
```

### Buddies
```
GET  /api/buddies?level=&course=&search=
POST /api/buddies/connect          { toUserId }
PATCH /api/buddies/connect/:id     { status: 'accepted'|'rejected' }
GET  /api/buddies/connections
```

### Messages
```
GET /api/messages                    (all conversations)
GET /api/messages/:otherUserId       (thread)
```
*Sending happens over Socket.IO: `socket.emit('dm:send', { toUserId, content })`*

### Rooms
```
GET  /api/rooms
POST /api/rooms    { name, desc, tag }
```

### Progress
```
GET /api/progress
PUT /api/progress  { checkedTopics: { topicId: true } }
```

### Quiz Results
```
POST /api/quiz/result   { subject, score, total }
GET  /api/quiz/results
```

---

## Socket.IO Events

| Event | Direction | Payload |
|---|---|---|
| `dm:send` | client→server | `{ toUserId, content }` |
| `dm:new` | server→client | message object |
| `dm:read` | client→server | `{ fromUserId }` |
| `room:join` | client→server | `{ roomId }` |
| `room:leave` | client→server | — |
| `room:message` | client→server | `{ roomId, content }` |
| `room:message` | server→client | message object |
| `room:history` | server→client | array of messages |
| `webrtc:offer` | client→server | `{ toUserId, offer }` |
| `webrtc:answer` | client→server | `{ toUserId, answer }` |
| `webrtc:ice` | client→server | `{ toUserId, candidate }` |
| `notification` | server→client | `{ type, fromName }` |
| `user:online` | server→broadcast | `{ userId }` |
| `user:offline` | server→broadcast | `{ userId }` |

---

## Upgrading the Database

The JSON file database works great for development and small deployments.
To switch to MongoDB:

```bash
npm install mongoose
```

Replace the `low(adapter)` calls in `server.js` with Mongoose models.
All the API logic stays the same — only the DB layer changes.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Server port |
| `JWT_SECRET` | *(change this!)* | JWT signing secret |
| `NODE_ENV` | `development` | `production` enables stricter settings |

**⚠️ Always change `JWT_SECRET` before going live.**

---

*OLDOON — Study Loud. Built for Gen Z students across India, Class 10 to PhD.*
