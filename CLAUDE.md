# SVA MFA Design — MFAD Playlist (handoff for Claude Code)

Owner: Minju (assistant to the chair, Randy). Weekly faculty playlists, archived on a self-built web page and announced on the department's existing Instagram.

## Where things live
- **Live site:** Vercel project `sva-mfad-playlist-site` (team `minjujang`). Auto-deploys from GitHub `mjwkd/sva-mfad-playlist-site`, branch `main`.
- **Code:** one self-contained file, `index.html` (~1.3 MB: CSS + JS inline, PP Neue Montreal woff2 and cover images embedded as base64). No build step. Vercel preset "Other".
- **Old prototype link (claude.ai artifact):** https://claude.ai/artifact/BDXWR6KDchD7nUEbyoA9o4 — frozen at the state of 2026-12-07; the GitHub repo is now the source of truth.
- Keep the local clone **outside iCloud** (e.g. `~/Projects/sva-mfad-playlist-site`). iCloud is full, and GitHub Desktop once grabbed a personal-documents folder by mistake. Never `git add` anything outside this folder.

## Workflow
Edit `index.html` → open it in a browser to check → `git commit` → `git push` → Vercel redeploys in about a minute → refresh the live URL.

## Page structure (single page, hash routing)
- `#home` — mock of the new SVA MFA Design site (from Randy's Figma "Example Homepage"): notice bar with Light/Dark switch, SVA seal, **spinning LP** (the newest playlist's cover as the label, with the current track in blue beside it) linking to `#playlist`, top nav, full-width red "SVA MFA DESIGN" hero, then Mission, Events, Student Work, Curriculum, Where They Are Now, Community, Newsletter, and the red footer.
- `#playlist` — the player (`<main class="app" id="player">`):
  - Top row: "← SVA MFA Design · MFAD Playlist" on the left, Light/Dark on the right.
  - Header block: big title (playlist name, or "All playlists" in Grid view) plus mono meta "6 tracks · Faculty name". A rule sits under it. The **Now playing widget** is on the right.
  - Tabs: **Swipe · Grid** on the left, **List →** on the right.
  - **Swipe:** 3D cover rail. Flip with sideways swipe, shift+wheel, click or arrow keys. Vertical scroll only moves the page. Click a cover to open the tracklist panel on its right. Click outside to close it.
  - **Grid:** big covers, about 4 per row (minmax 320px). Clicking one opens the Expand view directly, with no swipe step.
  - **List:** square popover box on the right (dot tag + name + "N tracks · Faculty name"). It **stays open** while swiping, and the playlist in view is highlighted (black fill and a left bar). The covers slide 190px left so nothing hides under the box. Close it with "List ✕" or Esc. On phones it closes when you pick a playlist or tap outside.
  - **Expand view:** 12-column layout. Cover and facts (Picked by / Description / Tracks) on the left. The chart on the right has separate **Title | Artist** columns, artists wrap instead of being cut, and a "Play ↗" link per track.
- Footer under the player.

## Now playing widget
- Rounded card: blue equalizer bars plus "NOW PLAYING" (mono) and the playlist name.
- A record half out of its sleeve: it slides out and spins while playing, and slides back when paused.
- Title with the artist in grey below, a blue progress bar with times, and |◀ ▶ ▶| buttons (the play button is a blue circle), plus ↗ to open the track in the listener's own app.
- Plays the **newest playlist**. Each track's 30-second Apple Music preview comes from the iTunes Search API (JSONP, `callback=`). If that fails, it falls back to a silent, simulated run labelled "(silent preview)".

## Music links
- No per-app source tags. Each track opens `https://song.link/<original url>`, where listeners pick Spotify, Apple Music, YouTube and so on.
- Demo tracks with no real link fall back to a Spotify search.
- Faculty can send whatever link they have.

## Design tokens
- **Type:** PP Neue Montreal (Randy's files, embedded) for names, titles and artists. IBM Plex Mono for numbers, meta, labels and buttons. Player titles are Neue Montreal 400 with letter-spacing ~.02em, and small sans text ~.03em. The user dislikes tight tracking.
- **Light:** paper #ffffff, ink #111112, grey #66666b, line #d8d8d5.
- **Dark:** paper #000, ink #f1f1ed, grey #a3a3a8, line #333.
- **Site colours:** blue #2b5be6, red #ff2a1a.
- **Covers:** light-grey sleeve #e4e4e1 with a very faint shadow. Each cover has a ring motif made from the playlist's track colours.
- **Demo playlists:** Kerning at 2AM, Final_FINAL_v7, Swiss Grid Sunday, Pantone Mood Board, Lorem Ipsum Disco. Faculty names are placeholders ("Faculty name").

## User preferences learned
- Readability first: generous line spacing, darker greys, no tiny or faint text.
- Minimal UI: no corporate or "UX-kit" chrome. Square boxes preferred to rounded panels, except the playful widget.
- No hover-only interactions. Nothing should overlap or jump unexpectedly.
- Real icons for player controls (▶ ❚❚ |◀ ▶|), not words.
- Reply in Korean, briefly. Work logs are written in English.

## Open items
- Confirm the PP Neue Montreal **web licence** before public launch. The GitHub repo is Public; consider making it Private.
- Replace demo tracks and placeholder faculty names with real data. Consider pulling real cover art via the iTunes Search API.
- Earlier explorations (MFADJ widget icon, playlist frame/cover format) were done in other chats in the "SVA MFAD Playlist" Claude project. Their files, such as `Playlist Cover Format.ai`, are in the user's iCloud "MFAD Playlist" folder.
