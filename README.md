# استاد · Agentic Teacher (MVP)

Urdu-speaking AI teacher + synchronized Three.js cutaway engine. Demo topic: **How a car engine works** (four-stroke cycle, ~2 minutes).

## Quick start (mock mode — zero Tavus minutes)

```bash
npm install
cp .env.example .env.local   # already defaults to MOCK
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) → Begin lesson.

- `NEXT_PUBLIC_MOCK_AVATAR=true` (default): placeholder avatar, canned Q&A, estimated speech timing. **No Tavus API calls.**
- Engine lab: [http://localhost:3000/debug/engine](http://localhost:3000/debug/engine)

## Environment

| Variable | Where | Default | Purpose |
|---|---|---|---|
| `TAVUS_API_KEY` | server only | — | Never sent to the browser |
| `TAVUS_PAL_ID` | server only | — | Your Urdu teacher PAL |
| `NEXT_PUBLIC_MOCK_AVATAR` | client | `true` | Skip all Tavus usage |
| `NEXT_PUBLIC_PREWARM` | client | `false` | Only for final demo: connect early on lesson page |

`.env.local` is gitignored. `.env.example` has placeholders.

## Demo script (mock)

1. Home → topic prefilled → **Begin lesson**
2. **Start lesson** — 3D cues advance with mock narration
3. Mid-lesson, ask e.g. «اسپارک پلگ کیا کرتا ہے؟» — animation pauses, canned Urdu answer, **Continue lesson**
4. Finish → quiz (3 MCQs)
5. **End lesson** / leave page — cleans up (no network in mock)

## Live Tavus (protect your 20 free minutes)

**Do not flip mock off until you are ready for a short supervised test.**

Conversation `properties` used (from [docs.tavus.io](https://docs.tavus.io/api-reference/conversations/create-conversation)):

- `languages: ["ur"]`
- `max_call_duration: 240` (4 minutes hard cap)
- `participant_left_timeout: 30`
- `participant_absent_timeout: 60`

Other guards:

- Create only on **Start lesson** (or prewarm if `NEXT_PUBLIC_PREWARM=true`)
- No auto-retry loops; manual Retry only
- Module guard against Strict Mode double-create
- `beforeunload` / `pagehide` → `navigator.sendBeacon('/api/tavus/end')`
- Dev HUD: `Live Tavus session: yes/no · elapsed`

### First live test (≤1 minute) — report events before full sync

1. Set `NEXT_PUBLIC_MOCK_AVATAR=false`, fill `TAVUS_API_KEY` + `TAVUS_PAL_ID`
2. Start lesson once → join → one Urdu `conversation.echo` line
3. Watch console for `[TavusAvatar] app-message (discovery)`
4. **End lesson** immediately
5. Confirm echo works with mic-enabled PAL (not Echo Mode). If echo fails, fall back to `overwrite_context` + `conversation.respond` with “Say exactly this in Urdu: …”

PAL setup: `npm run create-pal` (or dashboard). System prompt expects short Urdu answers; `languages: ["ur"]`; **full pipeline with mic** — not pure Echo Mode.

## Live teaching whiteboard

The Meet lesson view defaults to a **2D whiteboard** that updates as the teacher explains:

- **Client tool calling** — Tavus `conversation.tool_call` → `WhiteboardStore` → SVG board; results go back via `conversation.tool_result`
- **Step + speech fallback** — even without PAL tools registered, each lesson step and keyword utterances draw diagrams
- **Mock mode** — MockAvatar fires staggered `whiteboard_*` tool calls while “speaking”
- Toggle **Whiteboard / 3D** on the right tile anytime

Tool schemas live in `src/lib/whiteboard/tools.ts` (register on the PAL for best live behavior).

## Architecture

```
AvatarAdapter ← MockAvatar | TavusAvatar (Daily join + sendAppMessage + tool_call)
LessonPlayer  ← state machine; scene cues + whiteboard tools/heuristics
Whiteboard    ← client-executed whiteboard_* tools → live SVG board
EngineScene   ← crankAngle (0–720°) source of truth → piston/valves/particles
```

API key only in Route Handlers: `POST /api/tavus/conversation`, `POST /api/tavus/end`.

## Add a new topic later

1. New lesson JSON module (copy `src/lib/lesson.ts` shape)
2. New scene module / cues (or extend `EngineSceneController`)
3. Wire topic chip on the home page → `/lesson?topic=…`

## Stack

Next.js App Router · TypeScript · Tailwind 4 · Three.js · `@daily-co/daily-js` · Tavus CVI
