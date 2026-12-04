<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Notesy: a shared whiteboard. Draw together in rooms, live." src=".github/readme/hero-light.svg">
</picture>

Notesy (noʊtsi) is a shared whiteboard. Sign in, pick a room, and draw. Everyone in the room sees each stroke as it is drawn.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-it-works-dark.svg">
  <img alt="How Notesy works: sign in with Firebase, join a room on the Socket.IO server, draw with pen, eraser, undo and redo, and every stroke is relayed to everyone in the room." src=".github/readme/how-it-works-light.svg">
</picture>

- **Sign in** (`src/app/page.tsx`): Firebase Authentication, with email and password (and a verification email) or Google.
- **Board** (`src/app/board/page.tsx`): a canvas with a pen, an eraser, undo and redo, in light or dark.
- **Relay** (`server/server.js`): a Socket.IO server on port 3001. A client joins a room, and the server forwards its `begin-drawing`, `draw` and `finish-drawing` events to everyone else in it.

## Run it

1. Create `src/app/firebaseConfig.ts` (git-ignored) that exports your Firebase project's `firebaseConfig`.
2. The board connects to a hosted relay. To use your own, switch `src/app/board/page.tsx` to the commented `ws://localhost:3001` line.
3. Start both parts:

```bash
docker compose up          # the app on :3000, the relay on :3001
```

or

```bash
cd server && yarn && node server.js
yarn && yarn dev
```
