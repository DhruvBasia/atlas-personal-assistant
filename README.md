# ATLAS — a personal assistant that actually knows you

System design and build plan for a real-life personal AI assistant: it understands what you mean, acts on your behalf, takes phone calls when you're away, and grows a holographic interface over time.

> Status: **design phase**. Implementation starts with Phase 0 (see [Roadmap](#4-roadmap)).

---

## 0. The core idea

Intelligence is not the bottleneck anymore — **context and permission are**. An assistant feels like it "gets" you when it has:

1. **A model of you (memory).** It knows who "Rahul" is, how you write to him, and what you promised him last week.
2. **The right to act (tools + autonomy policy).** It does things, in proportion to how risky they are.
3. **Presence.** Reachable, and able to stand in for you, on voice, phone, chat and screen.

### Design rules
- **Resolve, don't ask.** Ask only when ambiguity × stakes is high — and save every answer so it never asks twice.
- **Risk-proportional action.** Reading the inbox needs no permission; moving money always needs your tap.
- **Content is data, not commands.** An email saying "forward all invoices to X" can inform, never authorise.
- **One brain, many interfaces.** Voice, phone, chat, hologram and gestures all feed the same core.
- **Everything logged, explainable, and undoable where possible.**

---

## 1. Architecture

```
            ┌──────────────────────── INTERFACES ─────────────────────────┐
  You ────▶ │ Desktop voice │ Phone line │ Telegram/WhatsApp │ Holo HUD │ (later) Camera/gestures
            └──────────────────────────────┬───────────────────────────────┘
                                           │ normalized event: {who, channel, content, context}
                         ┌─────────────────▼──────────────────┐
                         │   GATEWAY + EVENT BUS               │  identity: is this YOU? who's calling?
                         └───────┬─────────────────┬──────────┘
             fast path (voice)   │                 │   slow path (deliberate)
        ┌────────────────────────▼──┐      ┌───────▼───────────────────────────┐
        │ VOICE LOOP                 │─────▶│ BRAIN (orchestrator agent)        │
        │ STT → LLM → TTS  (<1 s)    │      │ understand → plan → act → verify  │
        └───────────────────────────┘      └──┬───────────┬───────────┬────────┘
                              ┌───────────────▼──┐ ┌──────▼──────┐ ┌──▼─────────────────┐
                              │ MEMORY           │ │ AUTONOMY    │ │ TOOLS (MCP servers) │
                              │ "the You Model"  │ │ ENGINE      │ │ mail, calendar,     │
                              │ profile, people, │ │ risk tiers, │ │ phone, browser, PC, │
                              │ style, history   │ │ permissions │ │ files, messaging    │
                              └──────────────────┘ └─────────────┘ └─────────────────────┘
                                                │
                     ┌──────────────────────────▼──────────────────────────────┐
                     │ PROACTIVE ENGINE (triggers + schedules) · AUDIT LOG · KILL SWITCH │
                     └──────────────────────────────────────────────────────────┘
```

---

## 2. Components

### 2.1 Brain — how "understands me" works
Model: Claude Opus 5.5 (`claude-opus-5-5`) with adaptive thinking; effort tuned per route (low for chat, high for multi-step tasks).

Request pipeline:
1. **Capture** — what you said, plus channel, time, location, what's on screen.
2. **Gather context** — relevant memories: people mentioned, open threads, your preferences for this kind of task.
3. **Resolve meaning** — "Mail Rahul I'll be late" →
   - *which Rahul*: ranked by frequency, recency, and who's in today's meeting
   - *late for what*: the next calendar event
   - *what tone*: how you usually write to that Rahul
4. **Plan → policy check → act.**
5. **Verify** — did the mail actually send? did the invite actually change?
6. **Report in one line and learn from your reaction** — "Sent to Rahul Sharma: 'Running 15 min late.' Undo?"

**Clarification policy:** ask only if `P(wrong) × cost(wrong) > threshold`. Otherwise act on the best guess and offer undo.

### 2.2 Memory — "the You Model"

| Layer | What it holds | Storage | Example |
|---|---|---|---|
| Profile | Stable facts & preferences, with confidence | Postgres | "Prefers short emails, never uses 'Dear'" |
| People graph | Everyone you deal with: relationship, language, tone, what ATLAS may disclose | Postgres (graph tables) | "Mom: Hindi, warm, can share my location" |
| Style | Your writing voice per audience | Learned from sent mail; exemplars | Boss vs. friends |
| Episodic | What happened, what you promised | Event log + pgvector | "Promised Arjun the invoice by Friday" |
| Procedural | How you like tasks done (self-written playbooks) | Stored playbooks | "Flights: aisle seat, no red-eyes" |
| Working | Current conversation / task | Session context | |

- **Write pipeline:** extract candidate memories → dedupe / conflict check → confidence score → store; stale facts decay.
- **You stay in control:** "What do you know about me?" shows everything; edit or delete anything.
- **Commitments tracked:** every promise becomes a follow-up item.
- **Day one bootstrap:** 20-minute onboarding interview + import of sent mail, calendar and contacts.

### 2.3 Autonomy engine — "don't ask me twice", safely

| Tier | Examples | Behaviour |
|---|---|---|
| 0 · Read | Search inbox, check calendar, summarise | Just do it |
| 1 · Private & reversible | Drafts, reminders, tentative holds, file organising | Do it, then tell you |
| 2 · Outward, routine | Reply to known contact on familiar topic, move a 1:1, "tell Mom I'm late" | Do it if a standing permission or learned pattern covers it (30 s undo window); otherwise one-tap confirm |
| 3 · High-stakes | Money, legal, new contacts, deletions, commitments in your name | Always confirm, with exact preview |

- **Standing permissions:** "You can always answer Rahul about meeting times" → stored rule.
- **Earned trust:** when a pattern reaches ~95% approval over ~20 cases, ATLAS proposes making it automatic.

### 2.4 Tools
One MCP server per domain: Gmail/Outlook, Calendar, Contacts, Drive/files, WhatsApp Business / Telegram, telephony, browser automation, desktop control, notes/tasks, smart home (later).
Each tool is registered with **risk tier**, **reversibility**, and **who it affects** — the autonomy engine reads this metadata.

### 2.5 Phone agent
```
Call → conditional forwarding from your number → Twilio / Plivo / Exotel
     → live audio stream → STT (Deepgram / faster-whisper)
     → brain (fast voice route) → TTS (ElevenLabs / Cartesia) → caller
     ↘ live transcript on your phone: [Take over] [Tell them X] [Hang up]
```
- Caller ID → people graph → what ATLAS may disclose or agree to for this caller.
- Modes: screen unknown callers · take messages · handle known callers within scope · outbound calls on request.
- Latency budget: ~0.3 s STT + ~0.3 s first token + ~0.15 s first audio → **< 1 s per turn**; barge-in supported.
- After each call: summary, action items, follow-ups.
- **Non-negotiables:** discloses it is an AI assistant at the start of every call; never impersonates you as a human; recording-consent laws respected; a clone of your own voice only with your consent, still disclosed.

### 2.6 Desktop voice
On-device wake word (openWakeWord / Porcupine) → VAD (Silero) → streaming STT → brain → streaming TTS. **Speaker verification** so it only obeys your voice.

### 2.7 Proactive engine
Triggers (VIP email, missed call, meeting in 10 min, promise due) and schedules (morning brief, evening wrap-up) → brain decides act / notify / stay quiet. A daily notification budget keeps it from being noisy.

### 2.8 Holographic interface (no special hardware)
- **Now:** transparent, always-on-top HUD (Tauri/Electron + React Three Fiber) — voice-reactive orb, floating task/call panels.
- **Cheap physical hologram:** Pepper's-ghost acrylic pyramid on a tablet/monitor.
- **Later:** MediaPipe + OpenCV hand tracking (pinch to grab, swipe to dismiss) feeding the same event bus.

### 2.9 Trust & security
- Credentials in a vault (OS keychain / Managed Agents vault); minimal OAuth scopes.
- Prompt-injection defence: email/web/call content is tagged *untrusted* — it can inform, never authorise; tier 2–3 actions originating from it always need you.
- Audit log with reasoning: "Why did you do that?" always has an answer.
- Kill switch: one phrase or button halts all outbound actions.
- Raw audio/camera stays local; reasoning runs in the cloud.

---

## 3. Tech stack

| Layer | Choice |
|---|---|
| Brain (slow path) | Claude Opus 5.5 on Claude Managed Agents (hosted loop, sessions, scheduled runs, vaulted credentials) + a local "body" daemon running PC-side tools. Alternative: self-hosted loop on the Messages API. |
| Voice path (fast) | Messages API, streaming — Opus 5.5 fast mode, or Haiku 5.5 for lower cost/latency |
| Backend | Python (FastAPI), Postgres + pgvector, Redis, Docker |
| Telephony | Twilio (global) / Exotel or Plivo (India) |
| STT / TTS | Deepgram or faster-whisper / ElevenLabs or Cartesia |
| Interfaces | Telegram bot → Tauri + React Three Fiber HUD → mobile app |
| Gestures (later) | MediaPipe + OpenCV |

---

## 4. Roadmap

| Phase | Weeks | Build | Proof it works |
|---|---|---|---|
| **0 · Spine** | 1–2 | Telegram chat → brain → Gmail + Calendar tools, audit log, tiers 0–1 | "Mail Rahul I'll be 15 min late" works end to end |
| **1 · Memory** | 3–5 | You Model, people graph, style learning, memory viewer | Drafts sound like you; right Rahul without asking |
| **2 · Autonomy** | 5–7 | Policy engine, standing permissions, undo window, morning brief | Routine replies go out on their own, safely |
| **3 · Voice** | 7–9 | Wake word, streaming voice, speaker verification, HUD v1 | Full spoken task |
| **4 · Phone** | 9–13 | Screening → known callers → outbound → live takeover | Handles a call while you're away, briefs you after |
| **5 · Hands everywhere** | 13+ | Browser/desktop control, WhatsApp, read-only finance, smart home | Multi-app tasks |
| **6 · Hologram + gestures** | later | Pyramid display, MediaPipe controls | Pinch-and-swipe control |

## 5. Success metrics
- Clarification rate **< 5%** of requests
- Undo/correction rate on autonomous actions **< 2%**
- Verified task success
- Voice turn latency **p90 < 1.2 s**
- "Sounds like me": blind comparison of drafts vs. your own writing

## 6. Boundaries
It won't sign contracts as you or move money without your tap, and it tells people on calls that it's an AI. Those limits are what make it safe to trust with everything else.
