# Timeline Tunes

A Hitster-style music timeline party game. A 30-second clip plays, you place it in
your timeline of years, right answers stay and wrong ones are discarded. First to
N cards wins.

**Play:** https://samuellabenne.github.io/TimeLineTunes/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. Single self-contained file, no build step. **Single source of truth.** |
| | Fonts: Luckiest Guy (display) + Fredoka (body), from Google Fonts. |
| `database.rules.json` | Firebase Realtime Database security rules. Paste into the console (see below). |

There is deliberately no build step. Edit `index.html`, `git push`, and GitHub
Pages serves it. React, Babel, Firebase and the QR library all load from pinned
CDN URLs.

> **Keep those versions pinned.** The previous build loaded `@babel/standalone`
> unpinned. unpkg started serving Babel 8, whose React preset emits an ESM
> `import` into a classic script, and the page rendered blank. The preset is now
> also explicitly registered with `runtime: "classic"` as a second line of defence.

## The deck

266 songs as `[title, artist, year, genre]`, genre being one of `hiphop`, `pop`,
`rock`, `dance`. The setup screen filters on genre and year range.

**Song indices are load-bearing.** Timelines and in-flight rooms store indices
into `SONGS`, so new songs must be *appended*. Reordering or inserting breaks
any saved room.

All 54 hip hop additions were checked against iTunes before shipping — every one
resolves to a playable preview.

## Music

Clip URLs for all 266 songs are **resolved ahead of time and shipped in the
`PREVIEWS` array**, in the same order as `SONGS`. Starting a song reads that
array and contacts no API at all.

> **Why, and don't undo this.** Two iPhones could not reliably reach
> `itunes.apple.com/search`: `fetch` threw `TypeError` in Safari and Brave
> alike, while Android and desktop on the same Wi-Fi were fine. Refreshing
> sometimes succeeded, so it was intermittent rather than blocked outright.
> That fits a shared egress IP (iOS Private Relay, the per-network "Limit IP
> Address Tracking" setting) hitting Apple's per-IP rate limit. A throttled
> reply carries **no CORS headers**, so the browser cannot surface a status
> code and it arrives as a bare `TypeError`, which reads like a dead network
> rather than a 403.
>
> The clips live on `audio-ssl.itunes.apple.com`, a different host, which
> stayed reachable from those phones throughout. Confirmed on-device: clip
> download and playback both pass while the search API still reports blocked.

The search API is only consulted now when a stored URL is missing or has gone
stale, in which case the audio element's `error` event triggers one live
lookup. On a phone where that API is blocked the fallback will not succeed, so
if clip URLs ever rot in bulk, re-resolve all 266 rather than leaning on it.

The clip plays **only on the phone of the player whose turn it is**. Nobody
else gets a player, which keeps other phones silent.

**Sound check** on the home screen runs the whole audio path on the device it
is tapped from and names the step that breaks. It also prints the build id, so
a phone serving a stale cached copy is easy to spot. Ask for its output before
debugging any "no clip" report.

A refused `play()` must never be reported as a missing clip. Safari refuses far
more readily than Chrome, and conflating the two is what made one Android phone
look like the only device where audio worked.

Spotify is used only for the *post-reveal* "play the whole thing" link. It is
deliberately not used for playback: full tracks need Premium, `preview_url` is
being withdrawn from the Web API, and the embed iframe shows the title and
artwork, which would spoil the guess.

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

### 1. Authorised domains — not needed

Firebase's *Authorised domains* list gates OAuth popup and redirect sign-in. It
does **not** gate anonymous sign-in, which is all this app uses. Verified from
the deployed site: anonymous auth and database writes both succeed from
`samuellabenne.github.io` with the domain absent from that list.

Only add it if you later introduce Google or email sign-in.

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
- Rooms are never deleted, so the database accumulates finished games. They are
  tiny, but there is no TTL.
- Timeline rail doesn't auto-scroll; awkward past ~8 cards on a narrow phone.
- No steal mechanic, which is where a lot of real Hitster's tension lives.
