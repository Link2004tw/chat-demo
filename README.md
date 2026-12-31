# chat-demo — web client for the chat platform

**Live interactive demo:** [link2004tw.github.io/projects/chat-platform/](https://link2004tw.github.io/projects/chat-platform/) — screen tour, encrypted code-word dictionary and code-word message demos for the platform.

A Next.js (App Router) web client for the [`chat-system`](https://github.com/Link2004tw/chat-system)
backend. It talks to the same Fastify + CouchDB + Clerk API as the Flutter
client ([`linkchat`](https://github.com/Link2004tw/linkchat)).

> **Status:** kept as a reference client. The Flutter app is the maintained
> client for the platform; this repo still runs against the current backend.

## Features

- **Chats** — rooms and direct messages, chat list with unread counts,
  last-message previews and live updates over WebSocket
- **Friends** — friend list, search users, send/accept/decline requests,
  blocked-user list
- **Rooms** — browse public rooms, create a room, invite by user search,
  leave / manage members and roles from the room settings sheet
- **Messages** — replies, message search, typing indicator, online presence,
  file and image messages, system messages, Markdown rendering (headings,
  code fences, bold/italic/strikethrough, auto-linked bare URLs)
- **Auth** — Clerk sign-in / sign-up; all API routes are protected by
  `middleware.js`

## How it talks to the backend

The browser never holds the backend URL for REST calls — every request goes
through a Next.js route handler under `app/api/**`, which forwards it with the
caller's Clerk JWT:

```
Browser ──▶ /api/chat/... (Next route handler)
              └─ lib/backendProxy.js
                   ├─ auth() → Clerk JWT → Authorization: Bearer <token>
                   └─ fetch(BACKEND_URL + backend path)
```

- `lib/backendProxy.js` — the shared forwarder used by every route in
  `app/api/**`: attaches the Clerk JWT, forwards query strings, passes the
  backend's status and JSON body back verbatim, and maps failures to
  `401` (no session) or `502` (backend unreachable).
- WebSocket connections are opened **directly from the browser** to
  `NEXT_PUBLIC_BACKEND_URL` (`ws[s]://<host>/ws/chat?chatId=…`), with the JWT
  passed in the `Sec-WebSocket-Protocol` header (`chat, <token>`).
- Real-time hooks: `app/hooks/useWebSocket.js` (per-room messages, presence,
  typing) and `app/hooks/useWebSocketChatUpdates.js` (chat-list updates).

## Requirements

- Node.js 20+ and npm
- A running [`chat-system`](https://github.com/Link2004tw/chat-system) backend
  with CouchDB (see the backend README)
- A Clerk application — the **same** instance the backend uses, since the JWT
  is verified by the backend

## Setup

```bash
npm install
cp .env.example .env    # then fill in the Clerk keys
npm run dev             # http://localhost:3000
```

### Environment variables

| Variable | Required | What it is |
|---|---|---|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | yes | Clerk publishable key (`pk_test_…` / `pk_live_…`) |
| `CLERK_SECRET_KEY` | yes | Clerk secret key (`sk_test_…`), used by `middleware.js` and the proxy routes |
| `BACKEND_URL` | no | Fastify backend URL used by the server-side proxy routes. Default `http://localhost:3001` |
| `NEXT_PUBLIC_BACKEND_URL` | no | Backend URL the browser uses for WebSockets. Default `http://localhost:3001` |

## Scripts

```bash
npm run dev     # next dev --turbopack
npm run build   # next build
npm run start   # next start
npm run lint    # eslint .
```

## Project layout

```
app/
  page.jsx                 landing page; redirects signed-in users to /chat
  chat/                    chat layout, room view, browse, new room, media
  friends/                 friends list and requests
  api/                     route handlers that proxy to the backend (using lib/backendProxy.js)
  hooks/                   WebSocket + data hooks (messages, friends, chat-list updates)
  components/              chat UI: sidebar, message list, input, settings, invites, friends
  store/chat-context.jsx   client-side chat state (React context)
lib/backendProxy.js        shared authenticated proxy to the Fastify backend
components/ui/             shadcn-style primitives (Radix + Tailwind)
```

## Notes

- `middleware.js` protects every route except `/`, `/sign-in*` and `/sign-up*`.
- `/api-docs` renders a Swagger UI pointed at `/api/swagger-json`; that route
  is not implemented in this repo, so the page currently loads an empty spec.
  The backend's own docs in
  [`chat-system`](https://github.com/Link2004tw/chat-system) are the reference.
- `tasks.md` is the development log kept while this client was built.
