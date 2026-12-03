<!-- Banner: add docs/banner.png here -->

<h1 align="center">OnlyChat</h1>

<p align="center">A room-based chat app over Socket.IO — pick a nickname and a room, and messages land for everyone in that room in real time.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-Express_+_Socket.IO-339933?logo=nodedotjs&logoColor=white" />
  <img alt="Netlify" src="https://img.shields.io/badge/Deployed-Netlify-00C7B7?logo=netlify&logoColor=white" />
  <a href="https://onlychatv1.netlify.app/"><img alt="Live Demo" src="https://img.shields.io/badge/Live_Demo-Open-2ea44f?logo=netlify&logoColor=white" /></a>
</p>

## What is OnlyChat?

OnlyChat is a deliberately small chat application: no accounts, no database — you type a username and a room id, and you are in. The server keeps a Socket.IO room per id and rebroadcasts messages to that room only, which makes it a compact reference for realtime fan-out. It is useful as a teaching example or as a base for a room-scoped chat feature.

## Screenshots

| Join a room | Chatting as "Alex" |
| --- | --- |
| ![Join a room](docs/screenshots/01-join-room.jpg) | ![Chat view](docs/screenshots/02-chat-alex.jpg) |

![Second user in the same room](docs/screenshots/03-chat-jordan.jpg)

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Room join | Username + room id form; the username is kept in `localStorage` | `client/src/App.js` |
| Realtime messaging | `join_room` and `send_message` events, with `receive_message` broadcast to the room | `server/index.js` |
| Room isolation | Server uses `socket.to(room).emit(...)`, so messages do not leak across rooms | `server/index.js` |
| Message list | Auto-scrolling message pane | `react-scroll-to-bottom` in `client/src/Chat.js` |
| Visuals | Animated particle background on the join screen | `react-tsparticles` |

### Status / Roadmap

- **No persistence.** Messages exist only in each browser's state; there is no database, history or offline delivery.
- **No authentication.** Any client can claim any nickname or room, so this is not safe for private conversations.
- **The client points at a deployed server.** `client/src/App.js` connects to `https://chat-app-server-fwg2.onrender.com/`; the localhost line is commented out. Change it to run fully locally.

## Architecture

```
Chat-App/
├─ client/                 # Create React App client
│  └─ src/
│     ├─ App.js            # join form, socket connection
│     ├─ Chat.js           # message list and input
│     └─ index.js
├─ server/
│  └─ index.js             # Express + Socket.IO, room broadcast
├─ docs/screenshots/
└─ Banner.png, Home.png, User1.png, User2.png
```

```mermaid
flowchart LR
    A[Browser A] <-->|Socket.IO| S[Node server]
    B[Browser B] <-->|Socket.IO| S
    S -->|socket.to room emit| A
    S -->|socket.to room emit| B
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Client | React 18, Create React App (`react-scripts` 5), react-router-dom 6, react-scroll-to-bottom, react-tsparticles |
| Server | Node.js, Express, Socket.IO 4 |
| Hosting | Client on Netlify, server on Render |

## Setup

### Prerequisites

- Node.js 16+ and npm

### Install and run

```bash
git clone https://github.com/ArshvirSk/OnlyChat.git
cd OnlyChat
```

```powershell
git clone https://github.com/ArshvirSk/OnlyChat.git
Set-Location OnlyChat
```

Server (terminal 1):

```bash
cd server
npm install
npm start                 # Socket.IO server on http://localhost:3001
```

Client (terminal 2):

```bash
cd client
npm install
npm start                 # http://localhost:3000
```

To talk to the local server, switch the connection in `client/src/App.js` from the Render URL to `http://localhost:3001`.

### Environment variables

Optional only: the server reads `PORT` (default `3001`) and `NODE_ENV`. No API keys are required.

## Testing

`client/package.json` includes `@testing-library` as a dependency and CRA's `npm test` runner, but the repository contains no test files.

## License

No license file is present in this repository.

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
