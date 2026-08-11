# CloneVerse™ — AI Digital Twin

A single-file, no-backend web app that builds a running model of you — your
traits, mood, energy, habits, and style — from what you actually write and
log, and lets you share a curated snapshot of it with friends. Every AI
feature calls the Claude API directly from the browser; every non-AI
feature is real local functionality, not a mockup.

**Live capability, stated honestly.** The app ships its own System Status
page that marks each subsystem `live` (real API call, real local logic) or
`not built` (deliberately scoped out, with a reason) — see [Engineering
philosophy](#engineering-philosophy) below.

---

## Tech stack

- **Vanilla HTML, CSS, JavaScript** — no framework, no bundler, no build
  step, no npm dependencies
- **No backend, no accounts** — the entire app is one `.html` file
- **`localStorage`** as the only persistence layer — one JSON state object,
  read and written on every change
- **Anthropic Messages API**, called directly from the browser
  (`anthropic-dangerous-direct-browser-access`) — model: `claude-sonnet-4-6`
- **Browser-native Web APIs doing real work**: `SpeechRecognition`
  (dictation), `SpeechSynthesis` (text-to-speech), `MediaRecorder` +
  `getUserMedia` (audio recording), `FileReader` (image/file uploads)

You bring your own Claude API key; it's held in memory for the session and
never sent anywhere except directly to Anthropic's API.

---

## Architecture

- **One global `state` object** holds everything the app knows about you —
  twin entries, mood logs, habits, wardrobe, friends, avatar data, and
  more.
- **`loadState()` / `saveState()`** serialize that whole object to/from a
  single `localStorage` key. Every mutation is followed by `saveState()`.
- **View switching, not routing.** The sidebar toggles which
  `<section class="view">` is visible via a CSS class — a single-page app
  with zero routing library.
- **Render functions per feature** (`renderFriends()`, `renderMyAvatar()`,
  `renderMeetupHistory()`, …). Pattern throughout: mutate `state` → 
  `saveState()` → re-paint the affected section from `state`. This is a
  manual version of what a framework would automate — a deliberate choice
  at this scale rather than a missing feature.
- **Two API entry points**: `callClaude(systemPrompt, userText)` for text,
  `callClaudeVision(systemPrompt, base64Data, mediaType)` for images. Both
  retry once on network failure or transient server errors
  (429/500/502/503/529) before surfacing an error. Every AI feature in the
  app routes through one of these two functions.

---

## Features

### Digital Twin & Personality Modeling
Write a journal entry, a note, or a message you were about to send.
CloneVerse reads it for tone, structure, and decision patterns and folds it
into a running trait model — not a one-off analysis, a model that updates
across every entry. Includes a trait-history view showing how each trait
has moved over time, and a correction mechanism: if the model or narrative
doesn't sound like you, you correct it directly, and that correction is
weighed into every future analysis.

### Emotional Intelligence (Serenity Space)
A mood check-in that names the emotion underneath what you wrote and
offers one grounded, specific suggestion — not a generic "take a break."

### LifeFit & Innergy
Log daily energy across four dimensions plus open habits. Coaching is
generated from the *pattern* across days, not just the latest entry.

### Family Mentor
An AI mentor a parent configures with a study plan and tone. Deliberately
**not** presented as the parent's voice or likeness — always disclosed as
AI, with progress visible to both parent and child in the same place. For
younger kids, a friendly made-up teaching mascot (always clearly a cartoon,
never a real or licensed character) runs quick letter/number games. This
was redesigned from an earlier "parent clone" concept specifically to
remove the impersonation angle — a deliberate ethics-driven scope change,
not an oversight.

### Social AI Agent
Describe what you need to write and where; drafts are generated using the
voice profile your Digital Twin has already learned. You stay in control —
nothing is sent or posted automatically.

### Digital Reflection Engine
Describe a friendship, conversation, or communication pattern from your
side of it. Reflects on *your* patterns only — it never claims to know
what the other person was actually thinking, since it only ever has your
account of things.

### Camera / Image Intelligence
Upload or snap one photo — handwritten notes, a whiteboard, a mind map, a
screenshot, a document — and CloneVerse extracts the useful content. One
still photo you choose and review, never a live or continuous camera feed.

### VibeCanvas™
Visual and creative tools built from what's actually logged elsewhere:
mood boards, concept maps, brainstorm clusters, goal roadmaps, an emotional
timeline, and analytics — plus a color-pattern reader grounded in your
actual mood-log words, and a themed inspiration board generator.

### MoodWear
Scan your wardrobe piece by piece, then get outfit combinations pulled
from your *actual* logged clothes — matched to mood, weather, and
occasion. Shown as a flat-lay preview, side by side; nothing is rendered
onto a photo of you.

### Voice Notes
Dictate instead of typing, via the browser's built-in speech recognition.
You control start/stop; nothing streams in the background. **Deliberately
transcript-only** — no audio is stored — a privacy tradeoff made on
purpose (contrast with Avatar Voice below, where storing the actual audio
*is* the point).

### Focus & Productivity
A real focus-session timer and a productivity score built from what's
actually logged — plus a Distraction Blocker journal (logged manually,
since a static page with no backend can't read other tabs or apps).

### Relationships & Social Insights
Describe an interaction or pattern in your own words and get a reflection
grounded strictly in what you wrote.

### Daily Life Assistant
Shopping lists, to-dos, expenses, travel, events, and groceries — all
local. "Reminders" means items are visibly flagged as upcoming, not a push
notification a static page can't actually send.

### Friends — snapshot sharing, not a fake social network
This app has no accounts and no server, so it genuinely can't connect two
browsers live. Instead: you curate a snapshot of exactly what you want to
share (mood board, twin avatar, wardrobe, etc.), export it as a file, send
it however you'd send any file, and your friend imports it locally.
Asynchronous, manual, and entirely opt-in by design — every sub-feature
below reuses this same file-exchange pattern rather than inventing a new
mechanism each time:

- **Reactions** — react to a shared snapshot with an emoji or note, send
  the reaction back the same way.
- **Style requests** — share wardrobe pieces and a question ("what goes
  with this?"); a friend picks a combination and sends a suggestion back.
- **Digital Twin avatar** — a first-person bio generated from your actual
  trait model, with a picture and a voice (see below), that a friend can
  view or chat with live, in their own session, using their own API key.
- **Twin Meetup** — pick a friend's avatar, an activity from eight casual
  options (hang out, cook, study together, explore a city, …), and a
  tone (wholesome / funny / adventurous / cozy) to generate a short,
  clearly-fictional scene of your two twins doing it together — for fun,
  never a claim about real behavior. Includes a **surprise-me** randomizer,
  a session-level cache so identical requests don't burn API calls twice, a
  short cooldown between generations, and a locally-saved, exportable
  history of past scenes.
- **Mutual-consent gate for romantic scenes** — "Go on a date" is walled
  off behind a two-file consent handshake: a `meetup_consent_request` file
  you send, a `meetup_consent_grant` file they send back after approving,
  matched against the friend record on import. Both a checkbox on your own
  side and an imported grant from theirs are required before generation
  unlocks, and either side can revoke at any time, which clears both flags.
- **Avatar picture** — no AI image generation is faked here (that needs a
  separate paid image API not wired into this project). Instead: emoji
  presets across anime / cartoon / animal styles, or upload your own
  picture (capped at 1.5MB, stored as base64 in `localStorage`).
- **Avatar voice** — a real ~8-second recording of your own voice via
  `MediaRecorder`, playable and removable, included in an exported
  snapshot only behind its own separate opt-in checkbox (kept apart from
  the main avatar share since voice is more sensitive than text). Also:
  browser-native text-to-speech to read any avatar's bio aloud, picked
  from your system's installed voices — not a character or voice clone.

### Search
One local search across everything logged — twin entries, mood check-ins,
corrections, reflections, mentor tasks, wardrobe items. Instant, no API
call.

### Privacy Center
Everything CloneVerse knows lives in this browser's local storage, full
stop. This page makes that concrete: view it, export it, or delete it, all
in one place.

### System Status
The subsystem-by-subsystem `live` / `not built` breakdown referenced
throughout this README, visible inside the product itself rather than
buried in documentation no one reads.

---

## Engineering philosophy

The single most defensible decision in this project is the **live vs.
not-built split**, stated plainly rather than faked:

| Capability | Status | Why |
|---|---|---|
| Trait modeling, mood analysis, mentor chat, reflections, etc. | **Live** | Real Claude API calls, one system prompt per feature. |
| Wardrobe matching, focus timer, search, habit tracking | **Live** | Real local logic against `state`, no AI needed. |
| Voice dictation | **Live** | Browser `SpeechRecognition`; transcript-only by design. |
| Avatar voice recording & TTS readback | **Live** | Real `MediaRecorder` audio + browser `SpeechSynthesis`. |
| Twin Meetup consent gate | **Live** | Two-file request/grant handshake; no server needed to enforce mutual consent. |
| Friend-to-friend sharing | **Live** | Manual, file-based, fully opt-in — the honest version of "social" with no backend. |
| AI-generated avatar art (anime/cartoon images) | **Not built** | Would require a separate paid image-generation API not wired into this project. |
| Voice cloning (of the user or a character) | **Not built** | Would require a trained voice model and API this single file doesn't have. |
| Real-time / live sync between users | **Not built** | Would require real multi-user backend infrastructure. |
| Push notifications | **Not built** | A static page with no server cannot deliver them; "reminders" are visual flags instead. |

This matters more in an interview than any single feature: it shows the
judgment to say "no" to faking a capability, and to design the *shape* of
a feature (file-based consent, transcript-only voice notes, flat-lay
outfit previews) around what's actually buildable rather than papering
over the gap.

Other tradeoffs worth being able to defend:

- **Single-file, no-framework architecture** — appropriate at this scope;
  a framework runtime would add complexity without solving a problem this
  app actually has.
- **API key handling** — held in memory only, never persisted to
  `localStorage`, documented openly as a deliberate tradeoff rather than
  hidden.
- **Different storage tradeoffs for different kinds of audio** —
  Voice Notes stores transcript-only (the raw audio has no product value
  once transcribed); Avatar Voice stores the real audio (the audio *is*
  the product), capped at 8 seconds and gated behind explicit opt-in.

---

## Getting started

1. Open `index.html` in any modern browser — no build step, no server.
2. Paste a Claude API key into the top bar and click **Use key**.
3. Start logging — the Digital Twin, mood check-ins, and every other
   AI feature work as soon as a key is set; local-only features (search,
   habit tracking, focus timer) work with no key at all.

Your data stays in that browser's `localStorage` unless you explicitly
export a snapshot to share.

---

## What's next

If this moved beyond a single-file demo, the next real infrastructure
investment would be:
- A thin backend proxy for the API key (so it's never in client code at
  all) and to enable real-time sync between friends' Twin data.
- A real image-generation integration for avatar art, with server-side
  size/rate limits instead of the current client-side caps.
- Object storage instead of base64 strings in `localStorage` for images
  and audio, once either needs to scale past a few users' data on one
  device.

---

## Author

Built by Soumili Ghosh, B.Tech Information Technology, IIIT Allahabad
(batch 2025–2029).
