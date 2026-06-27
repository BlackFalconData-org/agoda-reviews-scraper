# Agoda Reviews Scraper

Scrape guest reviews for any Agoda hotel — star ratings, full review text in the original language and translated, traveler and stay details, reviewer photos, and the hotel's official management responses. Pull one hotel or many, with an optional rating summary per hotel.

**[Agoda Reviews Scraper on Apify →](https://apify.com/blackfalcondata/agoda-reviews-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from the source on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from the source.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "hotelIds": [
    "542404"
  ],
  "maxReviews": 20,
  "sortBy": "mostHelpful"
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | — | Agoda hotel page URLs to scrape, in the standard Apify Start URLs format. Equivalent to Hotel URLs — use whichever you prefer. You can bulk-paste or upload a list here. |
| `hotelUrls` | array | — | One or more Agoda hotel page URLs. Paste the link to a hotel and its reviews will be collected. |
| `hotelIds` | array | — | One or more hotel ids, if you already have them. You can use this instead of, or together with, hotel URLs. |
| `maxReviews` | integer | `100` | Maximum total reviews to return across all hotels. |
| `maxReviewsPerHotel` | integer | — | Optional cap on the number of reviews returned for each individual hotel. Leave empty for no per-hotel limit. |
| `sortBy` | enum | `"mostHelpful"` | Order in which reviews are collected. |
| `reviewProviders` | array | — | Limit results to specific review sources. Leave empty to include all available sources. |
| `travelerType` | enum | — | Optional. Only return reviews from a specific kind of traveler. |
| `minRating` | integer | — | Optional. Only return reviews with a rating at or above this value (0–10). |
| `maxRating` | integer | — | Optional. Only return reviews with a rating at or below this value (0–10). |
| `reviewsFromDate` | string | — | Optional. Only return reviews written on or after this date (e.g. "2025-01-01"). |
| `language` | string | `"en-us"` | Language locale for review content where translations are available (e.g. "en-us"). |
| `currency` | string | `"USD"` | Currency context for the request (e.g. "USD"). |
| `includeHotelResponse` | boolean | `true` | Include the hotel's official response to each review when available. |
| `includeReviewerDemographics` | boolean | `true` | Include reviewer details such as country, traveler type, room type, and length of stay. |
| `includeUgcImages` | boolean | `true` | Include photo URLs uploaded by reviewers when available. |
| `includeHotelSummary` | boolean | `false` | Add one extra summary record per hotel with the overall score, sub-scores, and review counts. |
| `compact` | boolean | `false` | Output only core fields (ideal for AI-agent / MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields from each output record. Off by default to preserve dataset schema compatibility; turn on to slim output for LLM / agent consumption. |
| `incremental` | boolean | `false` | On repeat runs, only return reviews that are new since the previous run with the same state key. |
| `stateKey` | string | — | Optional. Stable identifier that links runs together for incremental mode. Leave empty to use a per-hotel default. |
| `emitUnchanged` | boolean | `false` | When Incremental Mode is on, also output reviews that are unchanged since the last run, plus a tombstone record for each review that has since been removed. Off by default — only new, updated, and reappeared reviews are returned. Note: every output record is billed, so turning this on returns (and bills for) more records per run. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of reviews included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for new reviews. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 23-field schema. Missing values are `null` — never omitted.

- `reviewId`
- `hotelId`
- `provider`
- `rating`
- `title`
- `text`
- `positives`
- `negatives`
- `originalTitle`
- `originalText`
- `translatedFrom`
- `translatedTo`
- `reviewDate`
- `checkInDate`
- `checkOutDate`
- `responderName`
- `responseText`
- `responseDate`
- `helpfulVotes`
- `unhelpfulVotes`
- `reviewer`
- `images`
- `scrapedAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "reviewId": "1127080043",
  "hotelId": 542404,
  "provider": "Agoda",
  "rating": 8,
  "title": "Overall satisfied.",
  "text": "Staff - All staff are very friendly  \nLocation - Very convenient location  \nLobby - Quite spacious with many comfortable sofas, making it very convenient for meeting guests  \nRoom …",
  "positives": null,
  "negatives": null,
  "originalTitle": "전반적으로 만족",
  "originalText": "직원- 모든 직원 매우 친철\n위치- 매우 편리한 위치\n로비- 매우 넓은 편이며 편안한 쇼파가 많이 있어서 손님 만나기에 매우 편리\n객실- 리노베이션을 한 것 같은데 OLD한 느낌. 청소를 깨끗한게 하고 침구도 나쁘지는 않은데 습기가 꽤 있어서 실내와 침구가 다소 눅눅함.\n조식- 음식 종류도 많고 괜찮음. \nGYM- 종류가…",
  "translatedFrom": "ko",
  "translatedTo": "en"
}
```

*Truncated — full records contain 23 fields. See Output fields for the complete schema.*

**[Try Agoda Reviews Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/agoda-reviews-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.003 |

See the [actor on Apify](https://apify.com/blackfalcondata/agoda-reviews-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Agoda Reviews Scraper](https://apify.com/blackfalcondata/agoda-reviews-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
