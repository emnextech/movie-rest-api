<div align="center">

# Movie API — Movie, TV & Sports Streaming API for Developers

**A fast, ad‑free streaming API: TMDb discovery metadata + resolved, ready‑to‑play streams, subtitles and downloads — for movies, full TV series and live sports — as clean, stable JSON.**

[![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](https://developers.emnexmovies.cc/status)
[![Developer Portal](https://img.shields.io/badge/developer%20portal-developers.emnexmovies.cc-3f6fe0?style=flat-square)](https://developers.emnexmovies.cc)
[![Base](https://img.shields.io/badge/base-api.emnexmovies.cc-blue?style=flat-square)](https://api.emnexmovies.cc)
[![Telegram](https://img.shields.io/badge/Telegram-@bughunter31-26A5E4?style=flat-square&logo=telegram)](https://t.me/bughunter31)

### → [**Developer portal & dashboard**](https://developers.emnexmovies.cc) · [**Get a free key**](https://developers.emnexmovies.cc) · [**Live docs**](https://developers.emnexmovies.cc/docs)

</div>

A hosted HTTP **movie, TV and sports API** that gives your app everything it needs to
build a streaming or discovery product — without running any scrapers, proxies, or
stream resolvers of your own. You call clean JSON endpoints; we handle the hard parts.

> **Get a free key in under a minute** at **[developers.emnexmovies.cc](https://developers.emnexmovies.cc)** —
> pick a username, no credit card. **One key also works for the Anime and Manga APIs.**

---

## Quick start

```bash
# 1. Get a free key at https://developers.emnexmovies.cc
# 2. Send it in the x-api-key header on every request:
curl "https://api.emnexmovies.cc/api/v2/trending" -H "x-api-key: YOUR_KEY"
```

- **Base URL** — `https://api.emnexmovies.cc` (the alias `https://api.7lm.app` also works)
- **Auth** — `x-api-key: YOUR_KEY` header (or `?api_key=` query param). Health check at `/health`.
- **One key, three APIs** — the same key works for **Movies/TV**, **Anime** (`/anime/*`) and **Manga** (`/manga/*`).
- **CORS‑enabled**, predictable JSON. Documented fields are additive — we don't remove or rename them without notice.

---

## Two ways in

| | **API v2 — recommended** | **API v1 — legacy** |
|---|---|---|
| IDs | **TMDb integers** + type `movie`\|`tv` (interoperates with everything) | opaque catalog strings from its own search |
| Metadata | Full TMDb discovery (trending, discover, genres, people, seasons…) | MovieBox catalog (homepage, trending, filter, search) |
| Streams | **Ad‑free HLS**, resolved & proxied (up to 1080p) | Multi‑quality **H.264 MP4** (360p–1080p) **+ download links** |
| Build new on | ✅ **v2** | only if you need MP4 downloads |

Both are live and supported. New projects should build on **v2**.

---

## API v2 reference (recommended)

All endpoints are `GET` under `https://api.emnexmovies.cc`. List endpoints return
`{ items, pager }`; a card is `{ id, type, title, year, poster, backdrop, rating, overview }`.

### Search & discovery
```
GET /api/v2/search/{query}?type=movie|tv|person
GET /api/v2/trending?window=day|week
GET /api/v2/popular
GET /api/v2/top-rated
GET /api/v2/now-playing
GET /api/v2/upcoming
GET /api/v2/discover?genre=&year=&sort=&minRating=
GET /api/v2/genres
```

### Titles, seasons & people
```
GET /api/v2/movie/{id}                         # overview, cast, runtime, trailer, imdbId
GET /api/v2/tv/{id}                            # seasons, networks, cast
GET /api/v2/tv/{id}/season/{n}
GET /api/v2/tv/{id}/season/{n}/episode/{e}
GET /api/v2/{type}/{id}/similar
GET /api/v2/{type}/{id}/recommendations
GET /api/v2/{type}/{id}/images|videos|credits|reviews
GET /api/v2/person/{id}
GET /api/v2/collection/{id}
GET /api/v2/find/{imdbId}?source=imdb_id       # resolve an IMDb id to a TMDb title
```

### Ad‑free sources
One call resolves a title to ready‑to‑play, **ad‑free HLS** — highest quality first.
Point hls.js, Vidstack, a native `<video>`, ExoPlayer or AVPlayer at the `url`.
```
GET /api/v2/sources/movie/{id}
GET /api/v2/sources/tv/{id}?season=&episode=
```

```jsonc
// GET /api/v2/sources/movie/27205
{
  "adFree": true,
  "sources": [
    { "quality": "1080p", "resolution": 1080, "url": "https://api.emnexmovies.cc/mhls?u=...", "type": "hls" },
    { "quality": "720p",  "resolution": 720,  "url": "https://api.emnexmovies.cc/mhls?u=...", "type": "hls" }
  ]
}
```

---

## Live sports
Live & upcoming matches — football, basketball, tennis, cricket, volleyball — with
teams, scores, leagues and resolved HLS. Pick a sport with `?sport=` (default `football`).
```
GET /api/sports/types
GET /api/sports/matches?sport=&page=
GET /api/sports/match/{id}?sport=
GET /api/sports/leagues?sport=
```

---

## API v1 reference (legacy — MP4 + downloads)
The original MovieBox‑backed API. IDs are opaque catalog strings from its own search.
Still supported; use it when you specifically want **multi‑quality MP4 with download links**.
```
GET /api/homepage
GET /api/trending
GET /api/filter?genre=&country=&page=
GET /api/search/{query}
GET /api/movie/{id}
GET /api/sources/{id}?season=&episode=         # multi-quality MP4 + downloads
GET /api/subtitles/{id}?season=&episode=       # VTT subtitle tracks
```

---

## Errors & limits
Standard HTTP status codes with a JSON `{ "error": "..." }` body.

| Code | Meaning |
|---|---|
| `401` | Missing or invalid API key |
| `403` | Key disabled or expired |
| `429` | Rate limit or monthly quota exceeded |
| `404` | Unknown endpoint or resource |
| `502` | Upstream busy — retry |

Each plan has a monthly quota and a per‑second rate. Free to start; **paid tiers from
$3/mo** add higher quotas and dedicated throughput — see the
[portal](https://developers.emnexmovies.cc).

---

## Building with an AI agent?
Paste this into Claude Code, Cursor or another agent to wire the API into your app:

```
Task: integrate the Movies API (v2).
Base: https://api.emnexmovies.cc   Auth: x-api-key header (one key also covers anime + manga).
IDs are TMDb integers + a type of "movie" | "tv". Streams come back as ad-free HLS.

Endpoints (GET):
  /api/v2/search/{q}?type=movie|tv|person
  /api/v2/trending|popular|top-rated|now-playing|upcoming
  /api/v2/discover?type=&genre=&year=&sort=&minRating=
  /api/v2/movie/{id}  ·  /api/v2/tv/{id}  ·  /api/v2/tv/{id}/season/{n}
  /api/v2/{type}/{id}/similar|recommendations|images|videos|credits
  /api/v2/find/{imdbId}?source=imdb_id
  /api/v2/sources/movie/{id}             (ad-free HLS)
  /api/v2/sources/tv/{id}?season=&episode=

Shapes:
  list -> { items: Card[], pager: { page, totalPages, totalResults } }
  card -> { id, type, title, year, poster, backdrop, rating, overview }
  srcs -> { adFree: true, sources: [{ quality, resolution, url, type:"hls" }] }

Build a v2 client with the x-api-key header; play sources with hls.js (native HLS on
Safari). Handle 401 (bad key) and 429 (quota). Reference: https://developers.emnexmovies.cc/docs
```

---

## Source code, custom plans, or questions
The full interactive docs and a free key are self‑serve on the
**[developer portal](https://developers.emnexmovies.cc)**. For source‑code access, a
self‑hosted deployment, or anything custom:

### **Email: support@emnexmovies.cc** · **Telegram: [@bughunter31](https://t.me/bughunter31)**

Send your use case (app type, expected volume, movies/TV/sports) and we'll get you set up quickly.

---

<div align="center">
<sub>

**Keywords:** movie API · movie streaming API · TV series API · free movie API ·
movie REST API · sports streaming API · soccer streaming API · HLS streaming API ·
movie metadata API · TMDb movie API · watch & download movies API for developers

Ad‑free resolved streams · built for developers · support@emnexmovies.cc

</sub>
</div>
