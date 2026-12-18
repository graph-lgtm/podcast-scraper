# Podcast Scraper: Apple Podcasts Search & Episodes

This podcast scraper searches the Apple Podcasts directory, or takes Apple Podcasts URLs, Apple IDs and RSS feed URLs, and returns one row per show and one row per episode. Episodes come from each show's public RSS feed, so it works for any podcast with a feed, not only the ones Apple lists. It is built for podcast monitoring, guest and sponsor research and transcription pipelines.

An episode row has the title, publish date, duration, episode and season numbers, episode type, explicit flag, description as text and HTML, audio URL, type and size, web link, GUID, artwork, the transcript URL when the feed lists one, and a `scrapedAt` timestamp. A show row adds author, categories, language, website, feed URL, Apple ID and URL, rating and rating count, episode counts, dates and the owner email when the feed publishes one. Download JSON, CSV or Excel, or read the dataset through the Apify API.

**Where it runs:** [https://apify.com/graphphd/podcast-scraper](https://apify.com/graphphd/podcast-scraper) on the Apify platform. **Price:** $1 per 1,000 episodes, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/podcast-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/podcast-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "podcasts": [
    "https://podcasts.apple.com/us/podcast/lex-fridman-podcast/id1434243584"
  ],
  "searchQueries": [
    "web scraping"
  ],
  "maxPodcastsPerQuery": 3,
  "maxEpisodesPerPodcast": 20,
  "maxResults": 100
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `podcasts` | list | prefilled: `["https://podcasts.apple.com/us/podcast/lex-fridman-podcast/` | Apple Podcasts URLs, Apple IDs or RSS feed URLs. |
| `searchQueries` | list |  | Find podcasts by name or topic (Apple Podcasts directory). |
| `country` | string | `"us"` | Country or storefront code. |
| `includeShowInfo` | boolean | `true` | Save one row with the podcast's own details (title, author, categories, feed URL). |
| `includeEpisodes` | boolean | `true` | Save one row per episode. |
| `episodesSince` | string |  | Only episodes published on or after this date (YYYY-MM-DD). |
| `maxEpisodesPerPodcast` | integer | `50` | Cap per podcast, newest first. |
| `maxPodcastsPerQuery` | integer | `10` | Cap per search query. |
| `maxResults` | integer | `5000` | Stop after saving this many rows in total. You pay per row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per episode. Fields in the sample: `appleEpisodeCount`, `appleId`, `appleRating`, `appleRatingCount`, `appleReleaseDate`, `appleUrl`, `audioBytes`, `audioType`, `audioUrl`, `author`, `categories`, `country`, `description`, `descriptionHtml`, `durationSeconds`, `episodeCount`, `episodeNumber`, `episodeType`, `explicit`, `feedUrl`, `guid`, `image`, `language`, `lastBuildDate`, `latestEpisodeAt`, `link`, `ownerEmail`, `podcastAppleId`, `podcastFeedUrl`, `podcastTitle`, `publishedAt`, `seasonNumber`, `title`, `transcriptUrl`, `type`, `websiteUrl`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the Apple Podcasts directory and each show's public RSS feed. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
