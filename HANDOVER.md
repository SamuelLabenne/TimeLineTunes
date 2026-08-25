# Timeline Tunes — handover

A Hitster-style music timeline party game. A song plays, you place it in your
timeline of years, right answers stay and wrong ones are discarded. First to N
cards wins.

Built in a single chat session with no ability to run or test the code. Treat
everything below marked **UNVERIFIED** as a claim that has never executed.

---

## 1. Files

| File | What it is |
|---|---|
| `timeline-tunes.jsx` | The whole app. Single React component, 1163 lines, no dependencies beyond React. Runs as a Claude artifact. |
| `index.html` | Same component, wrapped for self-hosting. React 18 UMD + Babel standalone from unpkg, transpiled in-browser. |

`index.html` is **generated from** `timeline-tunes.jsx` by a throwaway Python
script — it is not maintained separately. The transform is only three steps:

1. `import { useState, ... } from "react"` → `const { useState, ... } = React;`
2. `export default function App()` → `function App()`
3. Paste between the `<script type="text/babel">` tags, before the
   `ReactDOM.createRoot(...)` line.

**First thing worth doing: kill this arrangement.** Move to Vite + React,
one source of truth, real build output. The in-browser Babel transpile in
`index.html` costs ~1s of blank screen on a phone and pulls three CDN scripts.

---

## 2. Architecture

One component, `App`, holding everything. No router, no state library.

### Screens
`view` state switches between `home | setup | join | game`. Once `view === "game"`,
the screen is chosen by `game.phase` instead: `lobby | playing | reveal | over`.
Two overlapping state machines — worth collapsing into one.

### Game state
A single plain object, serialisable, because it has to travel over the wire in
multiplayer:

```js
{
  phase, players: [{ id, name, timeline: [songIdx], tokens, c }],
  order: [songIdx],   // shuffled deck, fixed at game start
  pos,                // index into order = current song
  turn,               // index into players
  target,             // cards needed to win
  pending: { slot, correct, idx } | null,
  log: [{ n, idx, correct }],
  winner, hostId, ts
}
```

`timeline` holds indices into the module-level `SONGS` array and is kept sorted
by year. Songs are never stored by value, only by index — so **any change to
`SONGS` ordering invalidates in-flight games and any persisted room.**

### Writes
All mutations go through `applyGame(fn)`. It deep-clones via
`JSON.parse(JSON.stringify())`, runs `fn`, stamps `ts = Date.now()`, and parks
the result in `writeRef`. A `useEffect` on `[game]` then flushes `writeRef` to
shared storage when online. Returning `null` from `fn` aborts the update.

This puts a side effect inside a `setState` updater. It survives StrictMode's
double-invoke only because the flush is idempotent. It is fragile — clean it up.

### Multiplayer
`window.storage` with `shared: true`, one key per room: `tt:room:{CODE}`.
Whole state in one key, deliberately, to stay under the rate limit. Every client
polls every 3s and accepts any state with a newer `ts`. Last write wins.

No locking. Safe in practice only because turns are sequential and just one
device acts at a time. **A host acting on behalf of an absent player
(`amHost` in `isMine`) can race the real player.**

For self-hosting, `index.html` shims `window.storage` against a REST endpoint if
you set `TT_SYNC`. A matching Cloudflare Worker (KV namespace `ROOMS`) is in an
HTML comment near the top of the file. Untested.

---

## 3. Audio — read this before touching anything else

This is the weak point of the whole project and the reason the game currently
leans on a human DJ.

**What was tried:** iTunes Search API (`itunes.apple.com/search`, no key, returns
30s `previewUrl` MP3s) via `fetch`, falling back to JSONP via injected `<script>`.
See `getPreview()`, `jsonp()`, `pickTrack()` around lines 397–453.

**What happened:** both paths fail inside the Claude artifact sandbox — the CSP
blocks outbound requests to everything except `api.anthropic.com`. Confirmed by
the user: every song reported "no clip found".

**UNVERIFIED:** whether it works from an ordinary origin. It has never been run
outside the sandbox. The iTunes Search API's CORS headers were never checked
(the build environment's egress allowlist didn't include Apple either). If CORS
is missing, the JSONP fallback should still carry it, but that is also untested.

**So the current design assumes no audio.** When `aStatus !== "ready"` the game
shows a DJ panel: one device reveals the title behind a full-screen modal, the
DJ opens it in Spotify, plays it, hands the phone back. The record-player UI is
still wired up and appears automatically the moment `aStatus === "ready"`, so if
you fix the fetch, the better experience returns with no other changes.

**Why not Spotify directly:** playback needs OAuth + a registered client ID +
Premium, and the embed iframe displays title and artwork, which spoils the game.
There are no Spotify track IDs anywhere in this codebase — every Spotify link is
a search URL built from artist + title (`spotifyUrl()`), which is why it works
without credentials and why it drops the user on a results page rather than the
track.

**Best path forward,** in rough order of payoff:

1. Verify iTunes previews from a real origin. Cheapest possible win.
2. If CORS blocks it, proxy through a Cloudflare Worker — ten lines, also solves
   multiplayer sync in the same deployment.
3. For real Spotify: Worker doing client-credentials flow → `/v1/search` →
   resolve track IDs once, cache them in the deck → embed or `preview_url`.
   Note Spotify has been removing `preview_url` from API responses; do not build
   on it without checking current behaviour.

---

## 4. Known problems

- **Song years are unverified.** 212 entries, all written from memory, no source.
  Several are judgement calls between single release and album release
  (`Toxic` 2003, `Clocks` 2002, `Sweet Child O' Mine` 1987, `Blinding Lights`
  2019). Since the entire game is "is this year right", this deserves a pass
  against MusicBrainz or Discogs before anyone plays it competitively.
- **Deck exhaustion is abrupt.** Run out of `order` and the game jumps to `over`
  with whoever has the longest timeline. No warning, no graceful ending.
- **`isMine` includes `amHost`,** so the host can act for any player. Convenient
  when a phone dies, a griefing vector otherwise, and it can race.
- **No reconnect.** Refresh a joined phone and `myId` is lost — that player
  can't act again. `myId` should persist to personal storage keyed by room code.
- **No presence.** No way to tell whether a joined player is still there.
- **Polling has no backoff.** Fixed 3s regardless of tab visibility or how many
  devices are connected.
- **Timeline rail doesn't auto-scroll** to the selected slot or to a newly
  revealed card. Gets awkward past ~8 cards on a narrow phone.
- **Token economy is thin.** Earn on an honour-system "I called it", spend one to
  skip. Real Hitster also allows stealing another player's placement, which is
  where most of the tension lives. Worth adding.
- **Accessibility gaps.** Slot buttons carry `aria-label`s, but there's no
  keyboard path through the rail and no live region announcing the reveal.
- **Deep-linking.** No `?room=CODE` support, so joining means typing four
  letters. A QR code on the host screen would suit the in-person setting better.

---

## 5. Things that are load-bearing, don't break them

- `checkSlot()` uses `>=` and `<=` on both sides deliberately — ties are correct
  in either adjacent gap. Tightening either comparison breaks duplicate years.
- The reveal card is spliced into the rail at `pending.slot * 2 + 1`. The rail is
  built as `[slot, disc, slot, disc, ..., slot]`, so that index depends on the
  interleave. Change the rail structure and fix this too.
- `getPreview()` caches nulls as well as hits in `previewCache`, intentionally —
  it stops a failed lookup retrying every render. It also means a transient
  network failure poisons that song for the session.
- The audio `useEffect` keys on `currentIdx`, which is unchanged during reveal.
  That's what stops the clip reloading when the answer is shown.

---

## 6. Styling

Hand-written CSS in the `CSS` template literal (line 235), injected as a
`<style>` tag. Deliberately **not** Tailwind — the artifact runtime has no
Tailwind compiler, so arbitrary values like `bg-[#0A0D13]` silently do nothing.
If you move to Vite you can switch to Tailwind properly, but the custom
properties at the top of `CSS` are the design tokens and are worth keeping.

Direction is late-night jukebox: near-black blue base, jukebox red, amber, mint
for correct answers. Condensed uppercase display type, monospace for years,
system sans for body. The spinning vinyl and the rail of year-cards are the two
signature elements — keep them if you reskin.

`prefers-reduced-motion` is respected for the spin and the reveal flip.

---

## 7. Suggested first session

1. `npm create vite@latest` → React, drop the component in, delete `index.html`
   and the generation step.
2. Extract `SONGS` to `songs.json` and verify the years against a real source.
3. Test whether iTunes previews resolve from `localhost` and from a deployed
   origin. That single answer decides whether this is a DJ game or an audio game.
4. Then either fix audio properly, or invest in the DJ flow (QR join, deck
   exhaustion, reconnect) and stop pretending audio is coming.
