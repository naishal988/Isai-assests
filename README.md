# ISAI — Sai Abhyankkar Discography & Interactive Music Showcase

[![Live App](https://img.shields.io/badge/Live%20App-Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://sithira-puthiri.naishalpnadiya988.workers.dev/)
[![Architect](https://img.shields.io/badge/Architect-Naishal%20Nadiya-0A0A0A?style=for-the-badge&logo=safari&logoColor=white)](https://naishal988.naishalpnadiya988.workers.dev/)
[![Media CDN](https://img.shields.io/badge/Media%20CDN-GitHub%20Releases-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/naishal988/Isai-assests)

**Live Experience:** [https://sithira-puthiri.naishalpnadiya988.workers.dev/](https://sithira-puthiri.naishalpnadiya988.workers.dev/)

---

## About ISAI & Product Vision

**ISAI** (*Music*) began as a standalone, single-track interactive audio and lyrics experience for *Sithira Puthiri* and evolved into a complete, distraction-free discography showcase celebrating composer **Sai Abhyankkar**.

Designed with spatial glassmorphic aesthetics and precision web audio engineering, ISAI brings together **7 curated collections, 64 primary tracks (70 total playable audio streams including multi-language editions), and 27 time-synchronized lyric sheets** inside a fast, uncluttered listening environment. Every surface is built to keep the focus on the music—zero visual noise, instant playback transitions, and responsive touch-ready controls across desktop and mobile devices.

---

## Core Features & User Experience

### Spatial Glassmorphic Interface
- **Single-Viewport Desktop Layout:** Built to fit cleanly within a full desktop viewport (`100dvh`) with no outer page scroll—pairing a dedicated **Independent Singles** quick-access sidebar with a filterable **Releases** shelf, a focused selected-release track view, and a floating glassmorphic bottom player deck.
- **Responsive Mobile-First Experience:** Adapts seamlessly on phones and tablets with an edge-to-edge horizontal **Independent Singles** strip, compact release cards, safe-area-aware docked controls, touch-optimized scrubbers, and zero horizontal page overflow.

### Real-Time Synchronized Lyrics
- **Exact-Timestamp Accuracy:** Lyrics advance in lockstep with the live audio clock with zero artificial offset, ensuring lines highlight at the exact moment they are sung.
- **Premium Expanded Lyrics View:** Opening the full-screen Now Playing overlay reveals a crisp, high-contrast lyric stage with subtle accent glow, clear visual hierarchy between past, active, and upcoming lines, smooth auto-centering, and instant snap-scrolling when jumping across a track.
- **Interactive Lyric Seeking & Regional Script Normalization:** Tap or click any lyric line to jump straight to that moment in the song (with Tanglish support across key tracks such as *Karuppu* and *Magale*). Instrumental, unplugged, reprise, and extended tracks without lyric files gracefully hide the lyrics panel rather than showing broken states.

### Instant Multi-Language Track Switching
Switch seamlessly between regional editions directly from the track row, bottom player deck, or expanded Now Playing view without losing your place in the album:
- **Dude:** *Oorum Blood* (`Telugu`), *Singari* (`Telugu`), *Nallaru Po* (`Telugu`)
- **O.M. - Operation Mole:** *Alaakaa Loova — OM Chapter 1* (`Hindi` & `Telugu`), *Veera Veera — Hindi* (`Telugu`)

### Smart Search & Collection Filtering
- **Live Discography Search:** Filter instantly across all 64 tracks, artists, release labels, and alternate language titles from the top search bar.
- **One-Click Collection Tabs:** Narrow the **Releases** shelf by collection (`All`, `Independent`, `O.M.`, `Dude`, `Karuppu`, `Baththa`, `Balti`, `Benz`) or click any album card to enter its dedicated tracklist with a single-tap **Play Release** action.

### Playback Controls, Queue & Keyboard Shortcuts
- **Fast-Start Streaming & Drag-Locked Seeking:** Tapping any track begins streaming immediately without buffering jitter inside the Play/Pause button. Scrubbing the timeline locks live updates while dragging and commits cleanly on release.
- **Queue & Repeat Modes:** Full **Shuffle** (with non-repeating pool selection and previous-track history) and **Loop** (`All`, `One`, `Off`) controls synced across the docked bar and expanded overlay.
- **OS & Lock-Screen Media Integration:** Integrates with native browser and device media controls, displaying track title, composer credit, album name, artwork, and live playback position.
- **Desktop Keyboard Shortcuts:**
  - `Space` — Play / Pause
  - `Left Arrow` / `Right Arrow` — Seek backward / forward by 5 seconds
  - `M` — Mute / Unmute
  - `Escape` — Close the Full-Screen / Expanded Now Playing view

---

## Complete Discography Catalog

| # | Collection / Album | Tracks | Multi-Language Editions | Synced Lyrics Coverage | Release |
| --- | --- | --- | --- | --- | --- |
| 1 | **Independent Singles** | 7 | — | 6 tracks *(Think Indie anthology; Unplugged excludes lyrics)* | `v1.0.0` |
| 2 | **O.M. - Operation Mole** | 20 | 3 *(Alaakaa Loova Hindi & Telugu; Veera Veera Telugu)* | 4 editions *(Tamil & Telugu)* | `v3.0.0` |
| 3 | **Dude** | 9 | 3 *(Oorum Blood, Singari, Nallaru Po in Telugu)* | 8 tracks | `v2.0.0` |
| 4 | **Karuppu** | 9 | — | 8 tracks *(Tanglish; Extended excludes lyrics)* | `v4.0.0` |
| 5 | **Baththa** | 10 | — | 1 track *(Magale — Tanglish)* | `v5.0.0` |
| 6 | **Balti** | 7 | — | — | `v7.0.0` |
| 7 | **Benz** | 2 | — | — | `v6.0.0` |
| **Total** | **7 Collections** | **64** | **6 Language Variants (70 Total Streams)** | **27 Synced Lyric Sheets** | `v1.0.0` – `v7.0.0` |

---

## Cloud Streaming & Media Delivery Architecture

To keep the web application ultra-lightweight and fast to load globally on Cloudflare Workers, all heavy audio assets are decoupled from the app bundle and delivered externally via **GitHub Releases CDN** ([`naishal988/Isai-assests`](https://github.com/naishal988/Isai-assests)) across versioned release tags (`v1.0.0` through `v7.0.0`):

- **HTTP Byte-Range Seeking (`206 Partial Content`):** Audio streams natively support instant random-access seeking without downloading the entire file upfront.
- **Connection Pre-Warming:** Early DNS/TLS preconnect hints and lightweight metadata warm-up on hover, touch, and upcoming queue items minimize startup latency when switching songs, while immediately yielding bandwidth to the active track on click.

---

## SEO & Entity Knowledge Graph

ISAI is engineered for clean search indexing, rich social previews, and verified creator attribution:

- **Canonical URL Continuity:** Preserves [`https://sithira-puthiri.naishalpnadiya988.workers.dev/`](https://sithira-puthiri.naishalpnadiya988.workers.dev/) as the authoritative canonical URL alongside an explicit `author` link to Naishal Nadiya's portfolio hub.
- **Rich Social & Search Metadata:** Complete OpenGraph (`og:*`), Twitter Card (`summary_large_image`), and descriptive meta tags reflecting all **7 collections and 64 tracks**.
- **Semantic Landmarks & `<noscript>` Fallback:** Structured semantic regions (`header`, `nav`, `main`, `section`, `footer`) paired with a crawler-readable `<noscript>` discography summary and `robots.txt` + `sitemap.xml` discovery.
- **JSON-LD `@graph` Knowledge Graph:** Connects the `WebApplication` and complete 64-track `MusicPlaylist` (`ItemList` of `MusicRecording` entities) directly to the canonical `Person` entity (**Naishal Nadiya / `naishal988`**) with cross-platform `sameAs` verification.

---

## Creator & Ecosystem Links

- **Architect & Creator:** Naishal Nadiya (`naishal988`) — System Architect & Cybersecurity Researcher
- **Live Website:** [https://sithira-puthiri.naishalpnadiya988.workers.dev/](https://sithira-puthiri.naishalpnadiya988.workers.dev/)
- **Main Portfolio:** [https://naishal988.naishalpnadiya988.workers.dev/](https://naishal988.naishalpnadiya988.workers.dev/)
- **GitHub:** [https://github.com/naishal988](https://github.com/naishal988)
- **LinkedIn:** [https://www.linkedin.com/in/naishal-nadiya/](https://www.linkedin.com/in/naishal-nadiya/)
- **DEV:** [https://dev.to/naishal988](https://dev.to/naishal988)
