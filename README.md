# ZCoder

ZCoder is a full-stack competitive-programming and Q&A platform built on the MERN stack. It combines a StackOverflow-style question/answer board with an in-browser code editor, live code execution, a Codeforces contest calendar, and real-time chat.

## Features

- **Questions & Answers** — post questions, answer, and comment (StackOverflow-style discussion)
- **In-browser Code Editor** — write and run Python, Java, or C/C++ code via [Judge0](https://judge0.com/)
- **Contest Calendar** — pulls upcoming contests live from the [Codeforces API](https://codeforces.com/apiHelp)
- **Real-time Chat** — WebSocket-based chat room
- **Google Authentication** — sign-in via Firebase Auth
- **User Profiles** — editable bio per user

## Tech Stack

| Layer     | Technology |
|-----------|------------|
| Frontend  | React 18, Redux Toolkit, Material UI, react-ace, react-quill |
| Backend   | Node.js, Express, WebSocket (`ws`) |
| Database  | MongoDB (Mongoose) |
| Auth      | Firebase Authentication (Google sign-in) |
| Code execution | Judge0 (via RapidAPI) |
| External data | Codeforces API |

## Project Structure

```
zcoder/
├── backend/
│   ├── models/       # Mongoose schemas (User, Question, Answer, Comment)
│   ├── routers/       # Express routes (questions, answers, comments, contests, users, code execution)
│   ├── db.js          # MongoDB connection
│   └── server.js       # Express app, WebSocket server, static file serving
├── frontend/
│   └── src/
│       ├── components/ # Chat, Calendar, Profile, Auth, CodeEditor, Questions, etc.
│       ├── app/         # Redux store
│       ├── features/    # Redux slices
│       └── firebase.js  # Firebase client config
└── package.json         # Root scripts
```

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended) and npm
- A [MongoDB](https://www.mongodb.com/) database (local or Atlas)
- A [Firebase](https://firebase.google.com/) project with Google sign-in enabled
- A [RapidAPI](https://rapidapi.com/judge0-official/api/judge0-ce) key for the Judge0 CE API

## Setup

1. **Clone the repo and install dependencies**

   ```bash
   git clone <repo-url>
   cd zcoder
   npm install              # root dependencies
   cd backend && npm install
   cd ../frontend && npm install
   cd ..
   ```

2. **Configure environment variables**

   Create a `backend/.env` file:

   ```env
   PORT=80
   MONGODB_URI=your_mongodb_connection_string
   RAPIDAPI_KEY=your_judge0_rapidapi_key
   ```

   > **Security note:** the current codebase has the MongoDB connection string and RapidAPI key hardcoded directly in `backend/db.js` and `backend/routers/CodeEditor.js`. Before deploying this project or pushing it anywhere public, move both into environment variables (`process.env.MONGODB_URI`, `process.env.RAPIDAPI_KEY`) and **rotate both credentials** — hardcoded secrets in source control are a security risk.

   Update `frontend/src/firebase.js` with your own Firebase project config, or move it into `frontend/.env` using `REACT_APP_`-prefixed variables.

3. **Run in development**

   From the project root, in two terminals:

   ```bash
   npm run server    # starts backend with nodemon
   npm run client    # starts React dev server
   ```

   - Backend: `http://localhost:80`
   - Frontend: `http://localhost:3000`

4. **Run in production**

   ```bash
   cd frontend && npm run build
   cd ../backend && node server.js
   ```

   The backend serves the built frontend from `frontend/build` and exposes the API under `/api`.

## API Overview

| Route | Description |
|---|---|
| `GET /api` | Health check |
| `GET/POST /api/question` | List / create questions |
| `GET /api/question/:id` | Get a single question |
| `POST /api/answer` | Post an answer |
| `POST /api/comment/:id` | Post a comment |
| `GET /api/contests/codeforces` | Upcoming Codeforces contests |
| `POST /api/users/create` | Create a user profile |
| `GET /api/users/bio` | Get a user's bio |
| `PUT /api/users/update` | Update a user's bio |
| `POST /api/code/execute` | Execute code (Python, Java, C/C++) |

## Contributing

Issues and pull requests are welcome. Please open an issue to discuss significant changes before submitting a PR.

## License

No license specified yet — add a `LICENSE` file to clarify usage terms.
