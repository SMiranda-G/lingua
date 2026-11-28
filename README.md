# Lingua

A language exchange app. People sign up, say which language they speak and which one they're learning, then find partners, add them as friends, and practise together over real-time chat and video calls.

## Features

- **Accounts and onboarding:** sign up, log in and log out with JWT sessions in httpOnly cookies. New users complete a profile with their native language, the language they're learning, a bio and a location.
- **Finding partners:** a home page that recommends other learners, excluding people you're already friends with.
- **Friends:** send friend requests, accept incoming ones, and see pending requests in a notifications page.
- **Real-time chat:** one-to-one messaging between friends, powered by Stream Chat.
- **Video calls:** start a call from any chat, powered by the Stream Video SDK.
- **32 themes:** switch the whole UI's look with the theme picker.

Supported languages: English, Spanish, French, German, Mandarin, Japanese, Korean, Hindi, Russian, Portuguese, Arabic, Italian, Turkish and Dutch.

## Tech stack

| | |
| --- | --- |
| Frontend | React 19, Vite, React Router, TanStack Query, Zustand, Tailwind CSS, daisyUI |
| Backend | Node.js, Express, MongoDB with Mongoose, JWT, bcrypt |
| Real-time | Stream Chat and Stream Video (`stream-chat`, `stream-chat-react`, `@stream-io/video-react-sdk`) |

## How it works

The Express API owns users, auth and friendships in MongoDB. When a user signs up or finishes onboarding, the backend also creates or updates that user in Stream. When the frontend opens a chat or call, it asks the backend for a short-lived Stream token (`GET /api/chat/token`) and connects to Stream directly with it, so the Stream secret never leaves the server.

```
React (Vite)  ──REST + cookie──▶  Express API  ──▶  MongoDB
      │                               │
      └──── Stream token ─────────────┘
      │
      └──▶  Stream Chat / Video  (messages and calls)
```

## API

All routes except signup and login require the auth cookie.

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| POST | `/api/auth/onboarding` | Save profile and language details |
| GET | `/api/auth/me` | Current user |
| GET | `/api/users` | Recommended partners |
| GET | `/api/users/friends` | Your friends |
| POST | `/api/users/friend-request/:id` | Send a friend request |
| PUT | `/api/users/friend-request/:id/accept` | Accept a friend request |
| GET | `/api/users/friend-requests` | Incoming requests and accepted ones |
| GET | `/api/users/outgoing-friend-requests` | Requests you've sent |
| GET | `/api/chat/token` | Stream token for chat and video |

## Running it locally

You need Node.js, a MongoDB database (local or Atlas) and a free [Stream](https://getstream.io) account.

**1. Backend**, in `backend/.env`:

```env
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET_KEY=any_long_random_string
STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret
NODE_ENV=development
```

> The Stream variables are spelled `STEAM_…` in the code, so use that spelling.

Keep `PORT=5001`: in development the frontend always calls `http://localhost:5001/api`.

`backend/src/server.js` exports the app for Vercel's serverless runtime and doesn't start a server itself. To run it locally, uncomment the `app.listen(...)` block at the bottom of that file.

**2. Frontend**, in `frontend/.env`:

```env
VITE_STREAM_API_KEY=your_stream_api_key
# production builds only: the deployed API, including /api
VITE_BACKEND_URL=https://your-backend.example.com/api
```

**3. Install and run** (two terminals):

```bash
cd backend && npm install && npm run dev
cd frontend && npm install && npm run dev
```

## Project structure

```
backend/src/
  controllers/   auth, user and chat logic
  middleware/    route protection (JWT)
  models/        User, FriendRequest
  routes/        /api/auth, /api/users, /api/chat
  lib/           MongoDB connection, Stream client
frontend/src/
  pages/         Home, Login, Signup, Onboarding, Notifications, Chat, Call
  components/    layout, navbar, sidebar, friend cards, theme picker
  hooks/         auth hooks built on TanStack Query
  lib/           axios instance and API calls
```
