# Reneo Live — Architecture & Execution Plan

Scope discipline: Part A only, end-to-end, before touching Part B. 8-hour budget.

## 1. Stack decisions

| Layer | Choice | Why |
|---|---|---|
| Frontend | React + TypeScript + Vite | Fastest DX, no SSR complexity needed for a demo, avoids Next.js server/client split overhead for something this small |
| Mobile-responsive | Single responsive web app (no React Native) | Brief explicitly says "two codebases are not expected." React Native adds build/signing/deploy time you don't have. Responsive web tested on a real phone satisfies A9 |
| Styling | Tailwind | Speed, easy responsive breakpoints for the live view |
| Backend/API | Supabase Edge Functions (Deno) | Only real backend need is the Agora token endpoint (must be server-side, A10) and any privileged writes. Avoids standing up a separate Node/Express service just for one endpoint |
| DB + Auth + Storage + Realtime | Supabase (Postgres) | Mandated by brief |
| Video | Agora RTC Web SDK | Mandated by brief |
| Deploy | Vercel (frontend) + Supabase (backend/DB) | Fast, free-tier deploy, matches "deployed URL" requirement |

Reasoning for skipping Node/Express even though it's your normal stack: Supabase Edge Functions cover the one piece of custom server logic needed (Agora token minting + any RLS-adjacent guard logic). Adding Express is another service to deploy, another set of secrets, another point of failure — not worth it inside 8 hours.

## 2. Data model (Postgres via Supabase)

```
profiles
  id            uuid PK, references auth.users(id)
  name          text
  avatar_url    text
  role          text check in ('seller','customer')
  created_at    timestamptz default now()

products
  id            uuid PK default gen_random_uuid()
  seller_id     uuid references profiles(id)
  name          text
  description   text
  price         numeric
  image_url     text
  stock         int
  status        text check in ('draft','active','archived')
  created_at    timestamptz default now()

live_sessions
  id            uuid PK default gen_random_uuid()   -- live_id
  host_id       uuid references profiles(id)
  product_id    uuid references products(id)
  status        text check in ('scheduled','live','ended')
  agora_channel text                                 -- derived from id, unique
  created_at    timestamptz default now()
  ended_at      timestamptz

chat_messages
  id            uuid PK default gen_random_uuid()
  live_id       uuid references live_sessions(id)
  user_id       uuid references profiles(id)
  message       text
  created_at    timestamptz default now()

cart_items
  id            uuid PK default gen_random_uuid()
  customer_id   uuid references profiles(id)
  product_id    uuid references products(id)
  quantity      int default 1
  created_at    timestamptz default now()
```

Viewer count: don't persist per-viewer rows in Postgres (write amplification for no reason). Use Agora's own RTM/presence channel or Supabase Realtime Presence on a `live:{live_id}` channel — count connected clients client-side. Cheapest correct answer for a demo.

## 3. RLS policy design (A10 — the section that eliminates candidates)

Core principle: every write is scoped to `auth.uid()`, never trusted from client-supplied IDs.

- `profiles`: user can select/update only their own row (`id = auth.uid()`).
- `products`: 
  - SELECT: public (customers need to browse/view during a live) OR scoped to `status = 'active'` for non-owners; sellers can select their own regardless of status.
  - INSERT/UPDATE/DELETE: `seller_id = auth.uid()` AND role check that the user is a seller. This is the direct answer to the brief's mandatory README question — a seller cannot delete another seller's product because the RLS policy filters the row by `seller_id = auth.uid()` at the database level, not the app level. Editing the ID client-side changes nothing; Postgres rejects the row match.
- `live_sessions`: INSERT/UPDATE restricted to `host_id = auth.uid()`; SELECT public.
- `chat_messages`: INSERT requires `user_id = auth.uid()`; SELECT public for participants of that live.
- `cart_items`: full CRUD restricted to `customer_id = auth.uid()`.

Agora tokens: never generated client-side. Client calls a Supabase Edge Function with `{live_id}`, the function verifies the caller's JWT, checks the session exists/is live, and returns a short-lived RTC token minted server-side with the Agora App Certificate (stored as an Edge Function secret, never shipped to the bundle).

## 4. Agora host/audience separation (A5)

- Seller joins the Agora channel with role `PUBLISHER` (host), publishes camera+mic tracks.
- Customer joins the same channel with role `SUBSCRIBER` (audience) — set via Agora's dual-stream / audience role at `client.setClientRole('audience')` before join. This must be explicit, not just "customer UI has no publish button" — the brief calls that out directly ("a hidden button is not access control"). Audience role is enforced by Agora itself, not by your UI.
- Seller controls (mute, camera off, switch camera, end live) call local track methods, then `end live` additionally writes `status = 'ended'` to `live_sessions` via a Supabase update guarded by the host RLS policy above.

## 5. Live view without losing the stream (A6)

Product panel as an overlay/drawer over the same mounted video component, not a route change. Video track element stays mounted in a fixed layout region; "View product" toggles a side panel (desktop) or bottom sheet (mobile) — same component tree, so Agora's local/remote video elements never unmount/remount and the stream is uninterrupted.

## 6. Realtime chat (A7)

Supabase Realtime (Postgres changes / broadcast) on `chat_messages` filtered by `live_id`. Insert via RLS-guarded write, broadcast picked up by both host and all customers subscribed to that channel. No separate chat infra needed — avoids adding a second realtime provider next to Agora.

## 7. Error handling map (A11)

| Failure | Handling |
|---|---|
| Camera permission denied | Catch `NotAllowedError`, show actionable banner ("enable camera in browser settings"), fall back to audio-only for seller if mic still available |
| Mic unavailable | Catch device error, allow going live video-only with a warning |
| Agora connection failure | Catch join/publish exceptions, show retry button, don't leave a stuck "connecting" spinner |
| Live already ended | Poll/subscribe to `live_sessions.status`; if `ended` while customer is watching, show "this live has ended" state, not a broken player |
| Product not found | Guard route/query, show fallback UI, no unhandled null render |
| Expired session | Supabase auth `onAuthStateChange` → redirect to login with a message, not a silent failure |
| Network interruption | Agora SDK reconnect events + Supabase Realtime reconnect; show a toast, don't lose local cart/chat draft state |

## 8. Time allocation (8-hour budget)

1. Supabase schema + RLS policies + seed — 1.5h
2. Auth + profile + role-gated routing — 1h
3. Product CRUD (seller) + storage upload — 1h
4. Agora integration: host publish, audience subscribe, controls — 2h
5. Live commerce view + product overlay + cart — 1h
6. Chat — 0.5h
7. Error handling pass + responsive pass — 0.5h
8. README (schema, RLS, architecture diagram, Part C answers) + deploy + video — 0.5h

If time runs out: cut Part B entirely, cut "switch camera," keep RLS and token security intact — the brief explicitly scores a smaller secured app above a bigger insecure one.

## 9. Architecture diagram (for README, ASCII)

```
[Seller Browser] --publish(host)--> [Agora SFU] --subscribe(audience)--> [Customer Browser]
      |                                                                        |
      | REST/RPC (JWT)                                                        | REST/RPC (JWT)
      v                                                                        v
                        [Supabase]
   ┌───────────-────┬───────────────┬───────-────────┬────────────────────┐
   │  Auth (JWT)    │  Postgres+RLS │  Storage       │  Realtime (chat,   │
   │                │  (profiles,   │  (product/     │  presence/         │
   │                │  products,    │  avatar images)│  viewer count)     │
   │                │  live_sessions,│               │                    │
   │                │  chat, cart)  │                │                    │
   └─────────────-──┴───────────────┴───────────-────┴────────────────────┘
                        |
                        v
              [Edge Function: mint Agora token]
              (verifies JWT, checks live_session, holds App Certificate secret)
```

## 10. Deployment

- Frontend → Vercel, env vars for Supabase URL/anon key only (safe to expose — RLS is the real boundary).
- Supabase project → hosted, migrations checked into repo (`supabase/migrations`).
- Edge Function secrets (Agora App ID + Certificate) → Supabase secrets, never in `.env` committed or in the frontend bundle.