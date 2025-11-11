# iChat — Simple WebSocket Chat (Express + Socket.IO)

A small real-time chat demo built with Express and Socket.IO. The server serves a static client from the `public/` folder and relays chat messages and typing feedback between connected clients.

## Features

- Minimal Express server (in `app.js`) with Socket.IO for real-time messaging
- Client UI in `public/` that supports: sending messages, receiving messages, "typing" feedback, and a live clients count
- Lightweight and easy to run locally for demo or learning purposes

## Requirements

- Node.js (14+ recommended)
- npm (or a compatible package manager)

## Install

Open a terminal in the project root (PowerShell on Windows):

```powershell
npm install
```

This installs `express`, `socket.io`, and `nodemon` (dev dependency used for `npm run dev`).

## Run

Start the server:

```powershell
npm start
```

Or run with automatic restarts during development:

```powershell
npm run dev
```

By default the server listens on port 4000 (or the port set in the `PORT` environment variable).

Example (PowerShell) to run on port 3000:

```powershell
#$env:PORT = 3000; npm start
```

Then open your browser at http://localhost:4000

## How it works (brief)

- The server (`app.js`) serves static files from `public/` and sets up a Socket.IO server.
- When a client connects, the server tracks the number of connected clients and broadcasts that count (`clients-total`).
- Clients emit `message` events when they send a chat message; the server broadcasts received messages to other clients as `chat-message`.
- Clients emit `feedback` events when the user is typing; the server forwards those as `feedback` to other clients.

## File map

- `app.js` — Express + Socket.IO server logic.
- `package.json` — project metadata and scripts.
- `README.md` — this file.
- `public/index.html` — client HTML + references to CSS/JS libraries.
- `public/main.js` — client-side JavaScript (connects to Socket.IO and updates the UI).
- `public/style.css` — client CSS.
- (optional) `public/message-tone.mp3` — the code references this audio file; if missing, no error occurs but message sound won't play.

## Front-end notes

- The UI uses Moment.js (via CDN) for relative timestamps and Font Awesome for icons.
- The client plays `message-tone.mp3` when receiving a message; add that file to `public/` if you want sound.

## Troubleshooting

- If the server fails to start, ensure dependencies are installed (`npm install`).
- If the Socket.IO client fails to load, check that `/socket.io/socket.io.js` is being served (the server must be running from the same origin).
- If client count stays at an unexpected number, confirm sockets connect/disconnect properly (server logs connection/disconnection with socket id).

## Extending

- Add persistence (e.g., store messages in a database) to allow message history.
- Add authentication/rooms for separate chat channels.
- Upgrade Socket.IO to latest stable version if required; check client/server compatibility.

## License

This project is provided as-is for learning and demo purposes. Add a license file if you plan to redistribute or use this code in a project with licensing requirements.
