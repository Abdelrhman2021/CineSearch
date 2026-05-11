# CineSearch

A dark, cinematic movie search website that lets users search for any movie or series using IMDb data, and watch it instantly via a single click.

## Features

- **Movie & Series Search** — Search any title using the OMDb API (powered by IMDb data)
- **Cinematic UI** — Dark Netflix-inspired design with smooth hover animations
- **Poster Cards** — Each result displays the movie poster, title, year, and type (movie/series/episode)
- **Play Button** — Hovering a card reveals a play button that redirects to `watchimdb.com`
- **IMDb Link** — Clicking the card (outside the play button) opens the official IMDb page
- **Pagination** — Navigate through large result sets with smart page controls

## Setup

### 1. Get a Free OMDb API Key

The site uses the [OMDb API](https://www.omdbapi.com/) to fetch IMDb data.

1. Visit → [https://www.omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx)
2. Sign up for the **free tier** (1,000 requests/day)
3. Check your email and activate the key

### 2. Add Your API Key

Open `index.html` and find this line near the bottom of the `<script>` block:

```js
const API_KEY = 'YOUR_OMDB_API_KEY';
```

Replace it with your actual key:

```js
const API_KEY = 'a1b2c3d4';
```

### 3. Open the File

Open `index.html` in any modern browser — no server or build step required.

## File Structure

```
index.html                        ← Single self-contained file (HTML + CSS + JS)
Movie Search with IMDb.html       ← Alternate version with IMDb integration notes
CineSearch IMDb Integration.md   ← Extended documentation
README.md                         ← This file
```

## Tech Stack

| Layer   | Technology                         |
|---------|------------------------------------|
| Markup  | HTML5                              |
| Styling | CSS3 (variables, grid, animations) |
| Logic   | Vanilla JavaScript (ES6+)          |
| Data    | OMDb API (IMDb data)               |
| Fonts   | Google Fonts — Bebas Neue, DM Sans |

## How It Works

### Search
Type a movie or series title into the search bar and press **Search** (or Enter). The app queries the OMDb API and returns up to 10 results per page.

### Redirect Logic
Each result card has an IMDb ID (e.g. `tt1234567`). Clicking the play button redirects to:

```
https://www.watchimdb.com/title/{imdbID}
```

## Notes

- The free OMDb API tier allows **1,000 requests/day**. For higher traffic, upgrade at [omdbapi.com](https://www.omdbapi.com/).
- Fully client-side — no backend, no framework, no build tools needed.
- All colors use CSS custom properties, making theming straightforward.
