# instagram hashtag api: HikerAPI Pricing, Real Request Costs, Official Meta Limits, and the Best Option for Each Use Case

If you need to pull posts and Reels by hashtag without Meta App Review, a connected Facebook Page, or the official 30-hashtag limit, HikerAPI is one of the strongest options. Its biggest advantage is price at volume, not a richer “latest posts” feed. Its hashtag endpoint returns Instagram’s relevance-ranked mix of posts and Reels, and its documentation explicitly says it cannot return hashtag posts by newest date.

For most paid HikerAPI users, the sensible starting point is **Standard at $0.001 per request ($1 per 1,000)**, unless you only want a tiny test. The 1,000-request Start tier works as a larger trial, but its $0.02 per-request rate is expensive if you keep using it for production.

You can [👉 start HikerAPI with 100 free requests](https://hikerapi.com/p/rj3yk7q8). HikerAPI uses prepaid request credit rather than a monthly subscription, and its published terms say the balance never expires.

*Disclosure: the HikerAPI links in this article are affiliate links. I may earn a commission if you buy through them, at no extra cost to you. The recommendation below still depends on whether HikerAPI’s endpoint behavior fits your job.*

## HikerAPI plans and pricing

All of these options are prepaid. They are not recurring subscriptions, and unused balance does not expire. “Requests included” below is the request volume shown in HikerAPI’s rate-limit table for each tier.

| Plan and billing | Price per request | Requests and rate limit | Key difference and purchase |
| --- | ---: | ---: | --- |
| **Free trial** — free | $0 | 100 requests; 1 request/second | Test the API and your parser; not enough for a serious hashtag crawl. [ Claim the HikerAPI free trial](https://hikerapi.com/p/rj3yk7q8) |
| **Start** — one-off prepaid credit | $0.02 ($20 per 1,000 requests) | 1,000 requests; 15 requests/second | Easy way to make 1,000 real requests, but costly for ongoing collection. [ Get HikerAPI Start credit](https://hikerapi.com/p/rj3yk7q8) |
| **Standard** — one-off prepaid credit | $0.001 ($1 per 1,000 requests) | 100,000 requests; 15 requests/second | The practical production starting point for most buyers. [ Buy HikerAPI Standard credit](https://hikerapi.com/p/rj3yk7q8) |
| **Business** — one-off prepaid credit | $0.00069 ($0.69 per 1,000 requests) | 434,000 requests; 15 requests/second | Lower unit cost without moving to the million-request tier. [ Buy HikerAPI Business credit](https://hikerapi.com/p/rj3yk7q8) |
| **Ultra** — one-off prepaid credit | $0.0006 ($0.60 per 1,000 requests) | About 1,000,000 requests; 15 requests/second | Best published unit rate, intended for very high volume. [ Buy HikerAPI Ultra credit](https://hikerapi.com/p/rj3yk7q8) |

HikerAPI’s pricing page summarizes the popular offer as **$1 per 1,000 requests** and its volume price as **$0.60 per 1,000**, which corresponds to the Standard and Ultra rows above.

Two account rules matter before you deposit a large amount:

- Once you unlock a rate by reaching its balance threshold, that rate stays on the account. HikerAPI says it does not downgrade if your balance later falls.
- Adding funds does **not** automatically move you to a cheaper tier. You have to select that tier yourself after reaching its threshold.

Every paid tier shares the published **15 requests per second** limit. Exceeding it produces `429 Too Many Requests`. HikerAPI’s retry guidance is to pause for 1–2 seconds and retry, while using a concurrency limiter in asynchronous code. You can inspect your current limit with `GET /sys/balance`; the response’s `rate` field contains your requests-per-second allowance.

## What HikerAPI’s Instagram hashtag endpoint actually returns

The relevant endpoint is:

http
GET https://api.hikerapi.com/g2/hashtag/medias


Authentication uses your API key in the `x-access-key` header. Pass the hashtag as `name`, without the `#`.

bash
curl -H "x-access-key: YOUR_TOKEN" \
  "https://api.hikerapi.com/g2/hashtag/medias?name=streetphotography"


Here is what you can expect, based on HikerAPI’s endpoint documentation:

- **Ranking:** Posts are ranked the way the app shows them.
- **Formats:** Posts and Reels are mixed.
- **Ordering:** They are ordered by relevance, not publication time.
- **Newest posts:** HikerAPI says Instagram no longer provides hashtag posts by date, so this endpoint cannot supply a chronological “newest first” feed.
- **Page size:** The first page usually contains about 8 items; later pages usually contain about 20. Treat these as typical values, not guarantees.
- **Output:** The response contains Instagram’s JSON inside `response`, with the next cursor in `next_page_id`.

That last detail matters for budgeting. A “1 request” call does not necessarily return 20 posts, and a call that returns 8 posts still consumes the same basic request allowance.

### Pagination, and why you should not save cursors for later

Take `next_page_id` from the response and pass it as `page_id`. Omit `page_id` on the first request. An empty value means there is no next page.

HikerAPI warns that its cursor is short-lived. Request the next page immediately; waiting can lead to duplicates.

python
import requests

BASE = "https://api.hikerapi.com/g2/hashtag/medias"
headers = {"x-access-key": "YOUR_TOKEN"}
params = {"name": "streetphotography"}

seen = set()

while True:
    response = requests.get(BASE, headers=headers, params=params, timeout=30)
    response.raise_for_status()
    payload = response.json()

    # Instagram's media objects are inside payload["response"].
    # Map their IDs according to the response shape you receive.
    page_items = payload.get("response", {}).get("items", [])
    for item in page_items:
        media_id = item.get("id")
        if media_id and media_id not in seen:
            seen.add(media_id)
            print(media_id)

    page_id = payload.get("next_page_id")
    if not page_id:
        break

    params["page_id"] = page_id


Inspect one real response before hard-coding a media-list field for your pipeline. HikerAPI returns Instagram’s underlying JSON, and the exact fields you need depend on whether you are storing captions, author data, media URLs, engagement metrics, or Reel-specific fields.

### The existence check can make a call cost 2 requests

This is the detail most cost comparisons miss.

Normally, `/g2/hashtag/medias` costs **1 request**. If the first page appears empty, HikerAPI checks whether the hashtag exists. That check costs one additional request, so the call can cost **2 requests** instead of 1.

A hashtag that is found is not checked again for five minutes.

You can pass `force=true` to skip the check. The call then always costs 1 request, but HikerAPI warns of the trade-off:

- A nonexistent hashtag may return unrelated media.
- It may return an empty successful response instead of `404`.
- Its Python SDK did not expose `force` for this endpoint at the time of the documentation, so use plain HTTP if you want to send that parameter.

For production collection, leaving the default check enabled is safer when you need to distinguish “this tag does not exist” from “this tag exists but has no visible results in this response.” Use `force=true` only when you have your own hashtag validation and can tolerate false positives.

python
params = {
    "name": "streetphotography",
    "force": "true",
}


### Which failures cost money

HikerAPI’s general charging rules are worth reading alongside the endpoint price:

- A `200` response costs what the endpoint costs.
- `400`, `403`, and `404` responses normally cost 1 request.
- `401`, `402`, `410`, `422`, `429`, and server errors are not charged under its published rules.

Do not model your budget as “only successful downloads cost money.” Malformed identifiers, authorization mistakes, or repeated `404` handling can consume request credit.

## A realistic cost calculation

Use this formula rather than multiplying your desired number of hashtags by a quoted price:

> Total billed requests = media-page calls + extra existence-check calls + billable error responses + retries you choose to make

Then multiply by your tier’s per-request price.

Suppose you make 100,000 one-request calls on Standard, with no billable errors. The request value is:

- `100,000 × $0.001 = $100`

If extra existence checks and other billable requests raise the total to 150,000 requests, the value becomes:

- `150,000 × $0.001 = $150`

On Start, the same 100,000 one-request calls would represent `$0.02 × 100,000 = $2,000` in request value. Start is therefore useful for a bounded 1,000-request evaluation, not an attractive long-term tier merely because its total pack looks smaller.

Page size also prevents a clean “cost per 1,000 posts” comparison. If you assume 20 posts on every page, you will underestimate the cost of first pages and smaller result sets. Measure your actual average items per billed request during the free trial, then apply that measured yield to your own keyword list.

## Why the official Instagram hashtag API is not interchangeable with HikerAPI

Meta’s official Hashtag Search API can be the right choice, especially when you want to build inside Meta’s documented platform and your research fits its limits. It is not simply a slower version of a third-party endpoint.

### Setup requirements

Official access requires App Review approval for:

- The **Instagram Public Content Access** feature
- The **`instagram_basic`** permission

Queries are made on behalf of an Instagram Business or Creator Account. For the Facebook Login flavor, you also need a User access token for an eligible Facebook user connected with the relevant Page. If the user’s Page role was granted through Business Manager, an additional permission such as `ads_management`, `business_management`, or `pages_read_engagement` may be required.

The normal flow is:

text
GET /ig_hashtag_search?user_id=<IG_USER_ID>&q=<HASHTAG>
    → get the hashtag node ID

GET /{ig-hashtag-id}/recent_media?user_id=<IG_USER_ID>
    → recent photos and videos

GET /{ig-hashtag-id}/top_media?user_id=<IG_USER_ID>
    → top photos and videos


The hashtag node ID is static and global. Meta’s documentation gives `17843857450040591` as the ID for `#bluebottle` across apps and app users.

### The 30-hashtag limit is stricter than “30 searches”

An Instagram Business or Creator Account can query at most **30 unique hashtags in a rolling seven-day period**.

Important details:

- Once queried, a hashtag counts against the limit for seven days.
- Repeating the same hashtag within that window does not consume another unique-hashtag slot and does not reset its original seven-day timer.
- Calling `/recent_media` or `/top_media` counts as querying the hashtag, even if you already know its ID and skip `/ig_hashtag_search`.
- You can query `recently_searched_hashtags` for an account to see the unique hashtags it has searched in the current week.

This makes the official API poorly suited to a job such as testing 500 niche keywords every morning, even though fetching media repeatedly for the same 20 approved tags can work well.

Other official restrictions include:

- No hashtag Stories support
- No emoji support in hashtag queries
- No commenting on hashtag media objects discovered through the API
- A generic error for hashtags Meta deems sensitive or offensive
- Public media only, with all the normal permission and App Review obligations

Media URLs are not guaranteed for every video. Meta says `media_url` is omitted for video containing copyrighted or licensed audio, including audio from Instagram’s audio library, and for videos flagged for copyright violations. For Reels, it can also be omitted when the owner has disabled Reel downloads and you are reading someone else’s media, including through hashtag search.

### A documented `top_media` change is coming on February 16, 2027

Meta’s current notice says that, beginning **February 16, 2027**, `top_media` will change across all API versions:

| Property | Current behavior | From February 16, 2027 |
| --- | --- | --- |
| Results per query | No fixed limit | Up to 200; after that, there is no `paging.next` cursor |
| Ranking | Existing ranking | A newer algorithm; results may include closely related posts that do not carry the hashtag |
| Media types | Photos, videos, carousels | Photos, videos, carousels, and Reels |
| Freshness | Real time | Each hashtag list refreshes about once an hour; paging during that hour returns the same list, and new posts can take about an hour to appear |

Meta says endpoint inputs and outputs, page size, permission requirements, `recent_media`, and the 30-unique-hashtag limit are not changing.

If your product needs more than 200 official results for a hashtag, or needs posts sooner than the new hourly refresh cycle, Meta’s own guidance points to `recent_media`. If your product depends on strict tag membership, test the new ranking behavior carefully before February 2027: a `top_media` result may then be related to the tag without actually containing it.

## HikerAPI versus other third-party hashtag APIs

Prices below are the published rates in the providers’ documentation, not estimates. Compare **requests**, not promises of “unlimited posts”: page sizes and returned fields differ.

| Provider | Relevant price | Hashtag result behavior | Weekly unique-tag cap and access model | Best fit |
| --- | --- | --- | --- | --- |
| **HikerAPI** | Start: $0.02/request; Standard: $0.001; Business: $0.00069; Ultra: $0.0006. Existence checks can make one call cost 2 requests. | App-style relevance ranking; posts and Reels mixed; no newest-by-date hashtag endpoint | No official 30-tag cap; API key; no Meta App Review described | High-volume popular-tag collection, creator discovery, and buyers already using HikerAPI’s wider Instagram endpoint set |
| **InstagramAPI.dev** | Top, recent, and hashtag search: 1 credit per request; hashtag analysis: 2 credits. Credits start at $8 per 1,000 and drop to $6 at volume. 50 free signup credits. | Separate top-ranked and newest-first feeds; post fields include caption, likes, comments, timestamps, author, media URLs, and a cursor. Also offers media counts, difficulty score, and velocity estimates. | No OAuth, business verification, or Meta App Review; API key only | Workflows that specifically need its newest-first feed, rich normalized post fields, or keyword and difficulty research |
| **igramapi.com** | 2 credits per successful call; works on every plan, including Free. A dollar cost cannot be calculated from the supplied information because the credit conversion price is not stated here. | Popular posts and Reels surfaced by Instagram, not an exhaustive list of every tagged post. `limit` from 1 to 50, default 12. | No unique-hashtag cap; API key | Users already holding its credits who want simple popular-post and Reel results |
| **OpenHandle** | $0.0025 per live request, or $0.002 after 100,000 requests in a month. Older cached data: $0.0005 for up to 24 hours old, $0.0001 for up to seven days, free for up to 30 days. | `sort=recent` or `sort=top`; a separate endpoint returns Reels; another returns hashtag metadata and Instagram’s trending flag | No weekly hashtag limit, business account, or app review; 100 free live requests | Users who value selectable recent/top sorting and can tolerate cached data to reduce cost |

### Where a competitor is the better buy

Choose **InstagramAPI.dev** instead if chronological newest-first collection is central to your product and its claimed feed behavior passes your own trial. Its normalized response also saves mapping work if you need fields such as `shortcode`, `like_count`, `comment_count`, `taken_at`, and nested author details immediately. HikerAPI is cheaper per base request, but its hashtag feed is relevance-ranked.

Choose **OpenHandle** if its `sort=recent` and `sort=top` split matches your application, or if its aged-data pricing fits a monitoring job that does not need live responses. Its pricing policy is also unusually clear: errors and invalid requests are not billed, while an empty result is billed as an answered request. A cursor used with a different hashtag, sort, or freshness setting produces a `CURSOR_MISMATCH` error, so do not share cursors across jobs.

Choose **igramapi.com** if you already use its plans and like receiving popular posts and Reels in a simple structure. Do not buy it from this comparison assuming it is cheaper: without its current credit price, the per-call cost in credits is not enough to calculate a dollar total. Its results are popular content, not an exhaustive archive of every post using the tag.

Stay with the **official Meta API** if compliance with Meta’s sanctioned access model matters more than keyword coverage, you can pass App Review, and 30 unique tags per rolling seven days is enough. It is also the right starting point when `recent_media` behavior and Meta’s documented support path matter more than scraping-style flexibility.

## The trade-offs to accept before buying HikerAPI

**Hashtag popularity results can be commercially noisy.** A G2 reviewer dated October 15, 2026 reported using HikerAPI for creator discovery and receiving many shops, brands, and news pages from hashtag search, requiring a separate filtering step. The same reviewer described a small test in which about 80 requests produced 125 candidate accounts, 60 detailed profiles, and recent-post data for 20 accounts. That is one user’s anecdote, not a guaranteed yield, but the filtering lesson is sound: a hashtag response is a candidate pool, not a verified list of independent creators.

Build filtering before you scale. Useful filters include:

- Exclude accounts whose bio or category clearly identifies a shop, agency, or news publisher.
- Deduplicate by stable account ID, not username.
- Require a minimum number of recent posts or a minimum interval between posting and collection.
- Fetch profiles separately and filter on location, language, followers, and bio keywords.
- Treat sponsored-looking captions as a label to inspect, not automatic proof that an account is or is not a creator.

**The free balance disappears quickly when you validate a workflow.** One hundred live requests can cover endpoint testing, cursor handling, and a sample hashtag list. It will not cover a broad creator-research pipeline that also fetches profiles and recent posts.

**Do not confuse a low price per request with a low price per qualified creator.** Your real cost includes existence checks, profile lookups, duplicate pages, irrelevant accounts, and filtering. Measure all four during the trial.

**Check connectivity from your own environment.** That same G2 reviewer reported a default-address Python request being blocked by Cloudflare and having to switch to an alternate non-Cloudflare address listed on the Tokens page. Your network may behave differently, but it is worth testing from the server, region, and HTTP client you will actually deploy.

## My recommendation

For a new buyer comparing an **instagram hashtag api** mainly on cost and breadth of Instagram data, HikerAPI earns a shortlist place. Use the free balance to test four things: your expected hashtags, non-English or niche tags, pagination speed, and the proportion of accounts your filters reject.

If the trial works, **Standard** is the sensible production tier for most projects. Its $0.001 rate is 20 times cheaper per request than Start’s $0.02 rate, while all paid tiers share the published 15-request-per-second limit. Move to Business or Ultra when your measured volume justifies reaching their balance thresholds; do not deposit for Ultra merely to admire a $0.60 per-1,000 headline rate.

If you need guaranteed newest-first hashtag posts, evaluate InstagramAPI.dev’s recent endpoint or OpenHandle’s recent sort instead. If you only research a small, stable set of hashtags and want Meta-sanctioned access, the official API may cost less engineering effort than any third-party integration.

If HikerAPI’s relevance-ranked model fits what you are building, you can [👉 create a HikerAPI account and use the 100 free requests to test your own hashtags](https://hikerapi.com/p/rj3yk7q8). Because later purchases are prepaid and the balance does not expire, buying more credit does not commit you to a renewal bill.
