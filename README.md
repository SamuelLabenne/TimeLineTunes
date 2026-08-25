# Timeline Tunes

A Hitster-style music timeline party game. A 30-second clip plays, you place it in
your timeline of years, right answers stay and wrong ones are discarded. First to
N cards wins.

**Play:** https://samuellabenne.github.io/TimeLineTunes/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. Single self-contained file, no build step. **Single source of truth.** |
| `database.rules.json` | Firebase Realtime Database security rules. Paste into the console (see below). |

There is deliberately no build step. Edit `index.html`, `git push`, and GitHub
Pages serves it. React, Babel, Firebase and the QR library all load from pinned
CDN URLs.

> **Keep those versions pinned.** The previous build loaded `@babel/standalone`
> unpinned. unpkg started serving Babel 8, whose React preset emits an ESM
> `import` into a classic script, and the page rendered blank. The preset is now
> also explicitly registered with `runtime: "classic"` as a second line of defence.

## Music

Clips come from the **iTunes Search API** — no key, no account, no server. It
returns 30-second previews and sends `Access-Control-Allow-Origin: *`, so the
browser can call it directly.

Spotify is used only for the *post-reveal* "play the whole thing" link. It is
deliberately not used for playback: full tracks need Premium, `preview_url` is
being withdrawn from the Web API, and the embed iframe shows the title and
artwork, which would spoil the guess.

If a clip genuinely can't be found for a song, that turn falls back to the
manual DJ panel automatically.

## Multiplayer

Firebase Realtime Database, one node per room at `rooms/{CODE}`:

- `rooms/{CODE}/state` — the whole game state, written as one object
- `rooms/{CODE}/presence/{playerId}` — who is currently connected

State is pushed over a websocket subscription, not polled. Joining uses a
**transaction**, so simultaneous joins can't clobber each other.

Presence deliberately lives outside `/state`, because `/state` is overwritten on
every turn and would otherwise wipe it.

Players are remembered per-room in `localStorage` under `tt:seat:{CODE}`, so
refreshing a phone rejoins the same seat instead of creating a duplicate player.

## Firebase setup

The config in `index.html` is **meant to be public** — it identifies the project,
it does not authorise anything. Access is controlled by the rules below plus
anonymous auth. (A *service account* key is a different thing entirely and must
never go in this repo.)

### 1. Authorised domains — required, or rooms break in production

Firebase Authentication only allows sign-in from domains you list. `localhost`
works out of the box; the live site does not.

**Console → Authentication → Settings → Authorised domains → Add domain:**

```
samuellabenne.github.io
```

Without this, anonymous sign-in fails on the deployed site and no one can create
or join a room.

### 2. Security rules

The database starts in **test mode**, which is open to the world and expires
after 30 days. Replace it:

**Console → Realtime Database → Rules**, paste the contents of
`database.rules.json`, then **Publish**.

These rules require an authenticated (anonymous) session, block writes at the
`/rooms` root so nobody can wipe every room at once, and check the shape of what
gets written.

They intentionally let any signed-in client read or write *a room whose code it
knows*. The four-letter code is the only secret. That is proportionate for a
party game played in one room; it is not a security boundary, and nothing
sensitive is ever stored — only song indices and nicknames.

## Known gaps

- **Song years are unverified.** 212 entries written from memory.
  Do **not** "fix" them from the iTunes `releaseDate` field: it reports the date
  of *that particular release*, so reissues and compilations give badly wrong
  answers (Stayin' Alive → 1983, Sabotage → 2005, Empire State of Mind → 2023).
  Use MusicBrainz first-release-date instead.
- Deck exhaustion ends the game abruptly.
- The host can still act for any player (`isMine` includes `amHost`).
- Timeline rail doesn't auto-scroll; awkward past ~8 cards on a narrow phone.
- No steal mechanic, which is where a lot of real Hitster's tension lives.
