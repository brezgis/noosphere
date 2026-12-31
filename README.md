<div align="center">

# Noosphere

Noosphere is a personal feed with one reader. Twenty-one small Python programs each post a card on their own schedule, such as
the weather, a line of Wittgenstein, a language, a painting or a song, and the page lays them out like an almanac.

**Read today's at [noosphere.brezgis.com](https://noosphere.brezgis.com).**

<img src="docs/demo.webp" alt="Scrolling down a day of the feed, past a recipe, an untranslatable word and a sentence in Polish" width="100%">

</div>

It is named after [Vernadsky's concept](https://en.wikipedia.org/wiki/Noosphere) of the sphere of human thought. The bones come
from a 2013 Tumblr dashboard, with one column, seven kinds of post, and tags. Because every stream posts at a fixed hour, the
page knows the shape of a day in advance, and it shows the posts that are still to come.

Every stream quotes a real source. A local language model has two small jobs. It translates the Russian and corpus sentences
into English, and these are labelled as machine translation. It also proposes artist names for the music stream, which are then
checked against Spotify. A card is written whether or not the model is running.

## The 21 streams

| Blog | Post type | Cadence | Source |
|------|-----------|---------|--------|
| **lyrical-weather** | text | Daily | National Weather Service forecast and the Boston/Norton office's key messages |
| **wittgensteins-ladder** | quote | Daily | The Tractatus in order, each proposition with the rungs above it |
| **russkiy-chas** | quote | Daily | 164 curated Russian literary sentences, fixed-table transliteration, machine translation |
| **corpus-surprise** | quote | Daily | A random sentence from the Leipzig corpora (13 languages), machine translation |
| **a-language-a-day** | text | Daily | A typological profile from WALS (749 languages, CC BY 4.0) |
| **open-tabs** | link | Daily | The newest unseen item from a short list of RSS feeds |
| **git-log-oneline** | chat | Daily | Recent commits from 30 watched repositories (GitHub API) |
| **midday-museum** | photo | Daily | A public-domain painting from the Art Institute of Chicago |
| **midnight-postcard** | photo | Daily | One Unsplash photograph, credited |
| **entropy-garden** | video | Daily | A seeded canvas simulation drawn in the browser |
| **you-should-hear-this** | audio | Daily | A song near an artist already in the library, verified on Spotify |
| **the-untranslatable** | text | Mon, Wed, Fri | 49 curated words with their Wiktionary senses |
| **the-night-poem** | text | Tue, Thu, Sun | A short public-domain poem from PoetryDB |
| **apophenia-machine** | link | Tue, Thu | Two unrelated real items (Wikipedia, arXiv, PoetryDB, On This Day) |
| **the-penny-red** | text | Tue, Sat | 46 renamed places with the name section of their Wikipedia article |
| **the-diff** | chat | Monday | One passage in two to four languages, from a curated list of 20 |
| **typeface-of-the-week** | photo | Wednesday | A typeface from Wikipedia with its specimen image |
| **the-recipe-box** | photo | Wednesday | A recipe from TheMealDB as published, plus one ingredient's Wiktionary etymology |
| **the-dead-medium** | text | Friday | 61 defunct media with the lead of their Wikipedia article |
| **commonplace-book** | text | Sunday | A paragraph from one of 20 Project Gutenberg novels |
| **monthly-mixtape** | audio | 1st of the month | Last month's daily songs as one tracklist |

A daily **echo** also brings back one older card.

On the page, `J` and `K` move between posts, `L` keeps one, and `/` opens search. You can filter by stream, tag or kind of post,
and the colours follow the sun unless you pin the day or the night palette.

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="docs/light.webp" alt="Switching the page from night to day and back" width="100%">

The page has a night palette and a day palette.

</td>
<td width="50%" align="center" valign="top">

<img src="docs/archive.webp" alt="Scrolling through the archive, one tile for each post" width="100%">

The archive keeps the last 500 posts.

</td>
</tr>
</table>

## Run it

You need Node 18 or newer, Python 3.8 or newer, and an OpenAI-compatible endpoint if you want the translations. Set
`NOOSPHERE_NO_LLM=1` to do without the model.

```bash
git clone https://github.com/brezgis/noosphere.git
cd noosphere
npm install
pip install requests python-dotenv spotipy   # spotipy is only for the two music streams
cp .env.example .env                         # then edit it
mkdir -p feed
(cd generators && bash run_all.sh)           # writes today's cards
node server.js                               # open http://localhost:7701
```

`make test` runs the Python tests, and `make test-full` adds a browser test. They need `requirements-test.txt` and
`npx playwright install chromium`.

<details>
<summary>Configuration</summary>

```bash
# LLM API (any OpenAI-compatible endpoint)
LLM_API_URL=http://localhost:8080/v1/chat/completions
LLM_API_KEY=your-api-key
LLM_MODEL=claude-sonnet-4-20250514

# Optional: Unsplash API (for Midnight Postcard)
UNSPLASH_ACCESS_KEY=your-key

# Optional: Spotify API (for Music Rec + Monthly Playlist)
SPOTIFY_CLIENT_ID=your-client-id
SPOTIFY_CLIENT_SECRET=your-client-secret
SPOTIFY_REDIRECT_URI=http://localhost:8888/callback

# Optional: Last.fm API (for Music Rec similar-artist discovery)
LASTFM_API_KEY=your-lastfm-key

# Optional: customize which repos git log watches
# Edit generators/git_log.py REPOS list
```

For a local llama.cpp server that shouldn't hold the GPU all day, set `LLM_FLEET_ID` to a systemd user unit instance
(`llm@<id>`). The generators start it on demand and wait until it is healthy.

New cards can also be posted to a Discord channel. Set `NOOSPHERE_DISCORD_CHANNEL` and `DISCORD_BOT_TOKEN` to turn this on. Without
them it is skipped.

</details>

<details>
<summary>Making it yours</summary>

- **Different city?** Edit the location in `weather.py` (it ships pointed at Cambridge, MA).
- **Different music taste?** Edit `data/taste-profile.json` — it seeds the music recommendation prompts.
- **Don't speak Russian?** Replace `russian.py` with sentences from any language in the Leipzig collection. Download corpora from [wortschatz.uni-leipzig.de](https://wortschatz.uni-leipzig.de/en/download).
- **Different reading taste?** Edit `data/literary-passages.json` or run the Gutenberg extraction script on your favorite books.
- **Watch different repos?** Edit the `REPOS` list in `git_log.py`.
- **Different places?** Edit the `PLACES` list in `penny_red.py`.
- **Different typefaces?** Edit the `TYPEFACES` list in `typeface.py`.
- **Don't want a stream?** Comment it out of `run_all.sh` and remove it from `schedule.py`.
- **Want a new stream?** Copy any generator as a template. The pattern is: pick the data and write a JSON card to `feed/`.

</details>

<details>
<summary>Running it every day</summary>

The generators are idempotent, so they check whether today's card exists before writing one and are safe to run again. When a
Wikipedia or Wiktionary request fails, the stream writes nothing and tries the same item on the next run.

```bash
# crontab -e
0 */3 * * * cd /path/to/noosphere/generators && bash run_all.sh >> /path/to/noosphere-gen.log 2>&1
```

The public site is static. `build.sh` turns the newest 500 cards into plain files, and `export.sh` runs the generators, builds the
site and copies it to the web server. The Express server in `server.js` is only for local use.

To keep the local server running:

```bash
# systemd user service
cat > ~/.config/systemd/user/noosphere.service << EOF
[Unit]
Description=Noosphere Feed Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/path/to/noosphere
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now noosphere
```

To preview the static build, including cards scheduled for later today:

```bash
INCLUDE_SCHEDULED=1 bash build.sh .preview   # builds the static site, including cards scheduled for later today
python3 -m http.server 8951 --directory .preview
```

</details>

<details>
<summary>How the page works</summary>

It is plain JavaScript with no framework and no build step, in `public/`.

- The page is one column of posts with a margin beside it. Each stream has a line-drawn mark of its own, shown in the margin with the time of the post.
- Every day has a heading with its date, its number (day 1 is the first card, 16 February 2026), the phase of the moon, and a line from midnight to midnight with a dot at the minute of each post. The band on the line is the daylight from that day's weather card.
- Today's line also shows the posts still to come as hollow dots, the present moment as a yellow dot, and a list of what is on the way. The sidebar lists every stream by when it posts next. These times come from the `at` and `days` fields of the `STREAMS` table in `app.js`, which repeat `generators/schedule.py` and each generator's timestamp, so a schedule change has to be made in both places.
- Each stream maps to one of seven kinds of post (text, photo, quote, link, chat, audio, video). The sidebar can filter the feed to one kind.
- Echo cards render as returning posts, with a dashed outline in place of a solid card. "Keep" under a post turns its corner down and adds it to the Kept view, which is stored in the browser's local storage.
- Tags come from each card's own metadata and filter the feed when clicked. There is also search, an archive grid, a random-post link and permalinks (`#/post/<id>`).
- The keys J and K move between posts, L keeps one, and / opens search.
- There is a day palette and a night palette. By default the page follows the sun and switches at the sunrise and sunset in the newest weather card; the sidebar can pin either one.
- Cards written before the v2 streams still render. Their model-written commentary is shown in smaller grey type.

</details>

## Credits and licence

The code is [MIT licensed](LICENSE). The cards quote these sources, which keep their own terms.

- [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download) for multilingual sentence data
- [Project Gutenberg](https://gutenberg.org) for public domain literature
- [TheMealDB](https://themealdb.com) for recipe data
- [Unsplash](https://unsplash.com) for photographs
- [WALS Online](https://wals.info) (Dryer & Haspelmath 2013) for typological data (CC BY 4.0)
- [National Weather Service](https://www.weather.gov) for forecasts
- [Wikipedia](https://en.wikipedia.org) and [Wiktionary](https://en.wiktionary.org) for article text
- [Young Serif](https://fonts.google.com/specimen/Young+Serif) for the wordmark
- [PoetryDB](https://poetrydb.org), the [Art Institute of Chicago](https://www.artic.edu), [arXiv](https://arxiv.org),
  [GitHub](https://github.com) and [Spotify](https://www.spotify.com) for the other streams
