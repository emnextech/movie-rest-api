<p align="center">
  <h1 align="center">7lm Movie API</h1>
  <p align="center">
    <strong>One API for Movies, TV &amp; Live Sports — ad‑free streams + rich metadata as clean JSON</strong>
  </p>
  <p align="center">
    <a href="https://developers.7lm.app">Portal</a> &middot;
    <a href="https://developers.7lm.app/docs">Documentation</a> &middot;
    <a href="https://developers.7lm.app/pricing">Pricing</a> &middot;
    <a href="https://developers.7lm.app/status">Status</a> &middot;
    <a href="https://t.me/bughunter31">Telegram</a>
  </p>
</p>

---

[![API Status](https://img.shields.io/badge/API-Online-brightgreen)](https://developers.7lm.app/status)
[![Streams](https://img.shields.io/badge/Streams-Ad--free%20HLS-blue)](https://developers.7lm.app/docs)
[![Catalog](https://img.shields.io/badge/Catalog-Movies%20%C2%B7%20TV%20%C2%B7%20Sports-orange)](https://developers.7lm.app/docs)
[![One key](https://img.shields.io/badge/One%20key-Movies%20%2B%20Anime%20%2B%20Manga%20%2B%20Music-8a5cf6)](https://developers.7lm.app)

## Overview

**7lm Movie API** is a hosted REST API that gives your app everything it needs to build a
streaming or discovery product — **TMDb discovery metadata** plus **resolved, ad‑free HLS
streams**, subtitles and downloads, for **movies, full TV series and live sports** — without
running any scrapers, proxies or stream resolvers of your own. You call clean JSON endpoints;
we handle the hard parts behind them.

### What you get

| | |
|---|---|
| **Catalog** | Movies, full TV series (seasons & episodes), and live sports |
| **Metadata** | TMDb‑native: trending, discover, genres, people, images, videos, credits |
| **Streams** | Resolved **ad‑free HLS**, up to 1080p, proxied — no iframes, no ads, no referer headaches |
| **Extras** | VTT subtitles, multiple dub languages, download links on the Max plan (v1) |
| **IDs** | TMDb integers + type `movie` \| `tv` — interoperates with everything |
| **One key** | The same key also unlocks the **Anime** (`/anime/*`), **Manga** (`/manga/*`) and **Music** (`/music/*`) APIs |
| **Format** | One predictable, CORS‑enabled JSON shape for web and mobile |

## Quick Start

### 1. Get your API key

Register at **[developers.7lm.app](https://developers.7lm.app)** — pick a username, free, no credit card.
The same key works for Movies, Anime, Manga and Music.

### 2. Make your first request

```bash
curl "https://api.7lm.app/api/v2/trending" \
  -H "x-api-key: YOUR_API_KEY"
```

### 3. Response

```json
{
  "items": [
    { "id": 27205, "type": "movie", "title": "Inception",
      "year": "2010", "rating": 8.4,
      "poster": "https://image.tmdb.org/t/p/w500/..." }
  ],
  "pager": { "page": 1, "totalPages": 500, "totalResults": 10000 }
}
```

- **Base URL** — `https://api.7lm.app` (the alias `https://api.emnexmovies.cc` also works)
- **Auth** — `x-api-key: YOUR_KEY` header (or `?api_key=` query param)
- **Health** — `GET /health`

## API Endpoints

Every list endpoint returns `{ items, pager }`; a card is
`{ id, type, title, year, poster, backdrop, rating, overview }`.

### Search & Discovery
Search and browse the full TMDb catalog.

```bash
GET /api/v2/search/{query}?type=movie|tv|person
GET /api/v2/trending?window=day|week
GET /api/v2/popular
GET /api/v2/top-rated
GET /api/v2/now-playing
GET /api/v2/upcoming
GET /api/v2/discover?genre=&year=&sort=&minRating=
GET /api/v2/genres
```

[Full docs →](https://developers.7lm.app/docs)

### Titles, Seasons & People
Full detail by TMDb id; `{type}` is `movie` or `tv`.

```bash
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

[Full docs →](https://developers.7lm.app/docs)

### Ad‑free Sources
One call resolves a title to ready‑to‑play, **ad‑free HLS** — highest quality first.
Point hls.js, Vidstack, a native `<video>`, ExoPlayer or AVPlayer at the `url`.

```bash
GET /api/v2/sources/movie/{id}
GET /api/v2/sources/tv/{id}?season=&episode=
GET /api/v2/subtitles/movie/{id}               # VTT subtitle tracks
GET /api/v2/subtitles/tv/{id}?season=&episode=
```

[Full docs →](https://developers.7lm.app/docs)

### Live Sports
Live & upcoming matches — football, basketball, tennis, cricket, volleyball — with teams,
scores, leagues and resolved HLS. Pick a sport with `?sport=` (default `football`).

```bash
GET /api/sports/types
GET /api/sports/matches?sport=&page=
GET /api/sports/match/{id}?sport=
GET /api/sports/leagues?sport=
```

[Full docs →](https://developers.7lm.app/docs)

### API v1 (legacy)
The original MovieBox‑backed API. IDs are opaque catalog strings from its own search. Use it
when you need **download links** (Max plan); new projects should build on v2.

```bash
GET /api/homepage
GET /api/trending
GET /api/filter?genre=&country=&page=
GET /api/search/{query}
GET /api/movie/{id}
GET /api/sources/{id}?season=&episode=         # streams, plus download links on the Max plan
GET /api/subtitles/{id}?season=&episode=       # VTT subtitle tracks
```

[Full docs →](https://developers.7lm.app/docs)

## Authentication

All requests take an API key in the `x-api-key` header (or an `api_key` query param):

```bash
x-api-key: YOUR_API_KEY
```

Register at **[developers.7lm.app](https://developers.7lm.app)** for a free key. The same key
works across Movies, Anime, Manga and Music. Movies serve a small anonymous allowance without a key;
send yours to lift the limits. You never need your own TMDb key.

## Pricing

One plan covers movies, TV, anime, manga and music. Movies and anime share the video hours.

| Plan | Price | Video hours / month | Manga and music requests / day | Support |
|------|-------|---------------------|--------------------------------|---------|
| Free | $0 | 10 | 1,000 each | Community |
| Starter | $3/mo | 500 | 10,000 each | Standard |
| Pro | $8/mo | 1,500 | 10,000 each | Priority |
| Max | $199/yr | 4,000 | 10,000 each | Priority |

Paid plans can add 500 more hours for $3.

[View pricing →](https://developers.7lm.app/pricing)

## Sample Responses

### Search / list

```json
{
  "items": [
    { "id": 27205, "type": "movie", "title": "Inception", "year": "2010", "rating": 8.4 }
  ],
  "pager": { "page": 1, "totalPages": 1, "totalResults": 1 }
}
```

### TV season

```json
{
  "id": 1399, "name": "Game of Thrones",
  "episodes": [
    { "episode": 1, "title": "Winter Is Coming", "air": "2011", "runtime": 62 }
  ]
}
```

### Ad‑free sources

```json
{
  "adFree": true,
  "sources": [
    { "quality": "1080p", "resolution": 1080, "url": "https://api.7lm.app/mhls?u=...", "type": "hls" },
    { "quality": "720p",  "resolution": 720,  "url": "https://api.7lm.app/mhls?u=...", "type": "hls" }
  ]
}
```

## Errors

Standard HTTP status codes with a JSON `{ "error": "..." }` body.

| Code | Meaning |
|------|---------|
| `401` | Missing or invalid API key |
| `403` | Key disabled or expired |
| `429` | Too many requests, or video hours used up |
| `404` | Unknown endpoint or resource |
| `502` | Upstream busy — retry |

## FAQ

**Q: What is the 7lm Movie API?**
A: A unified REST API that gives developers ad‑free, resolved streams plus rich TMDb metadata for
movies, TV series and live sports through one consistent JSON interface.

**Q: Do I need an API key?**
A: Yes for full access — get one free at [developers.7lm.app](https://developers.7lm.app). The same key
also works for the Anime, Manga and Music APIs. Movies serve a small anonymous allowance without a key.

**Q: What format are the streams?**
A: v2 delivers ad‑free **HLS** (`.m3u8`) that plays natively on mobile/Safari and via hls.js on desktop,
proxied through us. The legacy v1 API adds download links on the Max plan.

**Q: What IDs does it use?**
A: v2 uses **TMDb integers** with a type of `movie` or `tv`, so your catalog interoperates with
anything TMDb‑based. Use `/api/v2/find/{imdbId}` to resolve an IMDb id.

**Q: Can I use it in production?**
A: Yes — one stable, CORS‑enabled JSON shape; documented fields are additive (never removed or renamed
without notice). Paid plans include more video hours.

## Links

- **Portal & dashboard**: [developers.7lm.app](https://developers.7lm.app)
- **Docs**: [developers.7lm.app/docs](https://developers.7lm.app/docs)
- **Pricing**: [developers.7lm.app/pricing](https://developers.7lm.app/pricing)
- **Status**: [developers.7lm.app/status](https://developers.7lm.app/status)
- **Telegram**: [@bughunter31](https://t.me/bughunter31)
- **Email**: support@7lm.app

---

<p align="center">
  <strong>7lm Movie API</strong> &mdash; Movies, TV &amp; Live Sports, ad‑free, for developers<br/>
  <a href="https://developers.7lm.app">developers.7lm.app</a> &middot; support@7lm.app
</p>
