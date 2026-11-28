# System design interview study guide

Read the guide below on GitHub, or [download the interactive HTML guide](system-design-study-guide.html) using GitHub’s download button and open it in a browser to search and filter.

Covers all 36 prompts in the [Hello Interview high-level catalog](https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview): 16 public breakdowns, 16 Premium listings, and 4 practice-only listings. Premium and practice-only entries use independent solutions, not gated content. The diagrams show key flows, not complete implementations.

## How to rehearse

Confirm scope and the hardest constraint; sketch entities, interfaces, and a working baseline. Walk one write and one read end to end, then defend two scaling or failure choices. See the [delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). Treat design targets as rehearsal inputs, not production claims. Use notes in an interview only if the interviewer permits them.

## Question index

**Commerce & inventory:** [Local Delivery Service / Gopuff](#local-delivery-service--gopuff) · [Ticketmaster](#ticketmaster) · [Online Auction](#online-auction) · [Uber](#uber) · [Robinhood](#robinhood) · [Payment System / Stripe](#payment-system--stripe) · [Flash Sale](#flash-sale) · [Donations Website](#donations-website)

**Compute & scheduling:** [LeetCode](#leetcode) · [Job Scheduler](#job-scheduler) · [Notification System](#notification-system) · [ChatGPT](#chatgpt) · [GitHub Actions](#github-actions)

**Data & analytics:** [Price Tracking Service](#price-tracking-service) · [YouTube Top K](#youtube-top-k) · [Ad Click Aggregator](#ad-click-aggregator) · [Metrics Monitoring](#metrics-monitoring) · [Game Leaderboard](#game-leaderboard)

**Feeds & realtime:** [Facebook News Feed](#facebook-news-feed) · [Tinder](#tinder) · [WhatsApp](#whatsapp) · [Strava](#strava) · [Facebook Live Comments](#facebook-live-comments) · [News Aggregator / Google News](#news-aggregator--google-news) · [Google Docs](#google-docs) · [Online Chess](#online-chess)

**Files & media:** [Dropbox](#dropbox) · [Instagram](#instagram) · [YouTube](#youtube)

**Storage & search:** [Bitly / URL Shortener](#bitly--url-shortener) · [Yelp](#yelp) · [Distributed Cache](#distributed-cache) · [Distributed Rate Limiter](#distributed-rate-limiter) · [Web Crawler](#web-crawler) · [Facebook Post Search](#facebook-post-search) · [Food Review App](#food-review-app)

## Bitly / URL Shortener

**Easy** · Storage & search · Public breakdown

**Question:** Create a short URL for a long URL and redirect efficiently at high read volume.

**Design target:** Unique codes, redirects under 100 ms, and up to 1 billion links.

**Solution:** Allocate unique IDs in blocks and encode them as Base62. Store code → destination in a sharded key-value table. On redirect, look up edge/cache first, then the mapping; use 302 if mappings can change or each visit must reach your service.

```mermaid
graph LR
    n0["Client"]
    n1["Link API"]
    n2["Mapping store"]
    n3["Browser"]
    n4["Edge cache"]
    n5["Redirect API"]
    n0 --> n1
    n1 --> n2
    n3 --> n4
    n4 --> n5
    n5 --> n2
```

**Tradeoffs:** Decide what a cache hit means for click analytics. Base62 is encoding, not secrecy; use opaque random codes with conditional insert if guessing matters. Handle hot links at the edge and keep custom aliases unique.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) · [Back to index](#question-index)

## Dropbox

**Easy** · Files & media · Public breakdown

**Question:** Upload, download, share and sync files across devices, including large files.

**Design target:** Support files up to 50 GB; validate integrity and resume without re-uploading intact parts.

**Solution:** The metadata API authorizes uploads and hands out short-lived signed URLs for direct, resumable uploads. Commit a file version only after validating its uploaded parts. Store permissions and version metadata separately; deliver private downloads via authorized URLs.

```mermaid
graph LR
    n0["Client"]
    n1["Metadata API"]
    n2["File/ACL DB"]
    n3["Object storage"]
    n4["Change feed"]
    n5["Other devices"]
    n6["CDN"]
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n1 --> n4
    n4 --> n5
    n0 --> n6
    n6 --> n3
```

**Tradeoffs:** Keep a per-user change cursor for offline catch-up; push a hint rather than treating push as the only change log. Use version checks and conflict copies for simultaneous edits, and expire orphaned uploads.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) · [Back to index](#question-index)

## Yelp

**Easy** · Storage & search · Premium prompt · independent solution

**Question:** Search nearby businesses, read profiles and write reviews.

**Design target:** Search under 500 ms across 10 million businesses; tolerate modest index lag.

**Solution:** Keep canonical businesses and reviews in SQL with a unique (business, user) constraint if only one review is allowed. Publish changes to a geo/text search index with rating and review-count projections. Query by location and keyword, then apply ranking and filters.

```mermaid
graph LR
    n0["Client"]
    n1["Business API"]
    n2["SQL"]
    n3["Change stream"]
    n4["Geo/text index"]
    n5["Search API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n0 --> n5
    n5 --> n4
```

**Tradeoffs:** Search results can lag canonical writes. Maintain sum/count (including edits and deletes) or rebuild from source; avoid writing a naïvely averaged average. Hot businesses may need sharded counters and asynchronous merges.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/yelp) · [Back to index](#question-index)

## Local Delivery Service / Gopuff

**Easy** · Commerce & inventory · Public breakdown

**Question:** Show items deliverable to an address and accept orders without overselling local stock.

**Design target:** Aim for availability reads under 100 ms, but make stock checks authoritative at purchase.

**Solution:** Use a geo index to find nearby fulfillment centers and estimate travel times only for candidates. Read availability from fast projections, then reserve stock and record the order with a conditional SQL transaction at the chosen center.

```mermaid
graph LR
    n0["Customer"]
    n1["Availability API"]
    n2["Geo index"]
    n3["Inventory cache"]
    n4["Order API"]
    n5["Inventory DB"]
    n6["Fulfillment"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n0 --> n4
    n4 --> n5
    n4 --> n6
```

**Tradeoffs:** Cached availability is advisory; checkout is authoritative. For payment failures, expire or release reservations idempotently. A single-center order avoids cross-center transactions but may reduce assortment.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/gopuff) · [Back to index](#question-index)

## Ticketmaster

**Medium** · Commerce & inventory · Public breakdown

**Question:** Browse and search events, then book a specific seat without double-selling.

**Design target:** Search under 500 ms and absorb a single highly popular event; never sell a seat twice.

**Solution:** Serve browsing from cache and a search index. In the booking store, atomically change an available seat into a time-limited hold, then confirm only if the hold is still owned and valid after payment. Emit inventory changes asynchronously.

```mermaid
graph LR
    n0["Customer"]
    n1["Browse API"]
    n2["Search index"]
    n3["Waiting room"]
    n4["Booking API"]
    n5["Seat DB"]
    n6["Payment provider"]
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
```

**Tradeoffs:** Require the hold ID in confirmation; never hold a database lock while the customer pays. For viral events, meter admission in a waiting room; show live seat updates as hints and resolve payment/expiry races explicitly.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) · [Back to index](#question-index)

## Instagram

**Medium** · Files & media · Premium prompt · independent solution

**Question:** Publish photo/video posts, follow accounts and view a chronological home feed.

**Design target:** Design for 500 million daily active users and a feed read under 500 ms.

**Solution:** Clients upload directly to object storage; background workers make display variants and publish finalized posts. Materialize timelines of post IDs for ordinary accounts; merge high-fan-out authors at read time. Serve media via CDN.

```mermaid
graph LR
    n0["Creator"]
    n1["Object storage"]
    n2["Media workers"]
    n3["CDN"]
    n4["Post API"]
    n5["Post DB"]
    n6["Fan-out"]
    n7["Feed store"]
    n8["Viewer"]
    n9["Feed API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n0 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
    n8 --> n9
    n9 --> n7
    n8 --> n3
```

**Tradeoffs:** Split metadata from media, and check privacy on read if feed state may be stale. Maintain a stable (timestamp, post ID) cursor. Avoid making celebrity write spikes and large uploads compete with feed reads.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/instagram) · [Back to index](#question-index)

## Facebook News Feed

**Medium** · Feeds & realtime · Public breakdown

**Question:** Create posts, follow people and paginate an aggregated feed.

**Design target:** Keep feed reads under 500 ms and normal post visibility lag within one minute.

**Solution:** Store canonical posts and follow edges. Send post-created events to workers that write post IDs into follower timelines. On read, merge those timelines with recent posts from high-fan-out or read-time authors, then hydrate and filter.

```mermaid
graph LR
    n0["Author"]
    n1["Post API"]
    n2["Posts DB"]
    n3["Fan-out workers"]
    n4["Timelines"]
    n5["Reader"]
    n6["Feed API"]
    n7["Follow graph"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n6
    n6 --> n4
    n6 --> n2
    n6 --> n7
```

**Tradeoffs:** Pull-only makes many-following reads expensive; push-only makes a celebrity post expensive. Define cursor semantics around a consistent sort key, and check deletions or privacy at read time rather than trusting stale lists.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-news-feed) · [Back to index](#question-index)

## Tinder

**Medium** · Feeds & realtime · Public breakdown

**Question:** Find nearby candidates based on preferences, record swipes and notify both users on a mutual like.

**Design target:** Load candidates in under 300 ms; reciprocal likes must yield one match.

**Solution:** Use a geo/profile index and candidate cache for discovery. Write each swipe against a canonical pair key; atomically determine whether both sides liked and create at most one match, then publish notifications.

```mermaid
graph LR
    n0["App"]
    n1["Discovery API"]
    n2["Geo/profile index"]
    n3["Swipe API"]
    n4["Pair state"]
    n5["Match outbox"]
    n6["Notifications"]
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
```

**Tradeoffs:** Do not rely on two independent read-then-write requests to notice a simultaneous match. Precomputed candidates reduce latency but may go stale; a Bloom filter can accelerate 'seen' checks but should not make the final decision if false positives are unacceptable.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/tinder) · [Back to index](#question-index)

## LeetCode

**Medium** · Compute & scheduling · Public breakdown

**Question:** Browse coding problems, submit solutions for judging and view a live contest leaderboard.

**Design target:** Target results within five seconds and isolate every submission, including during a large contest.

**Solution:** Save submissions and enqueue judge jobs. Execute untrusted submissions in disposable isolated sandboxes with no outbound network and CPU, memory and time limits. Write authoritative verdicts, then update a read-optimized sorted leaderboard.

```mermaid
graph LR
    n0["User"]
    n1["Submission API"]
    n2["Job queue"]
    n3["Sandboxed runners"]
    n4["Verdict DB"]
    n5["Rank updater"]
    n6["Sorted leaderboard"]
    n7["Results API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n0 --> n7
    n7 --> n6
```

**Tradeoffs:** Do not execute submissions inside the API process. Control queue wait and favor per-user fairness during contests. Make rejudging and retries replace the correct verdict rather than awarding points twice.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/leetcode) · [Back to index](#question-index)

## WhatsApp

**Medium** · Feeds & realtime · Public breakdown

**Question:** Send direct/group messages and media, including offline delivery and multiple devices.

**Design target:** Target delivery under 500 ms for connected users, with reliable catch-up for offline recipients.

**Solution:** Use WebSocket gateways and a message service that durably appends to a per-chat ordered log before acknowledging send. Route live events to connected devices; reconnect from a per-device cursor or sequence number. Keep encrypted attachments in object storage.

```mermaid
graph LR
    n0["Sender"]
    n1["WebSocket gateway"]
    n2["Chat API"]
    n3["Chat log"]
    n4["Pub/sub"]
    n5["Recipient gateway"]
    n6["Recipient"]
    n7["Media storage"]
    n8["Sync API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n0 --> n7
    n6 --> n8
    n8 --> n3
```

**Tradeoffs:** Real-time pub/sub is an optimization, not durable delivery. Dedupe client retries and repair sequence gaps. If end-to-end encryption is in scope, discuss device keys, group membership changes and metadata exposure separately.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) · [Back to index](#question-index)

## Strava

**Medium** · Feeds & realtime · Premium prompt · independent solution

**Question:** Track runs and rides, display route/distance while recording, and share saved activities.

**Design target:** Support offline recording and local live stats with up to 10 million concurrent activities.

**Solution:** Record timestamped GPS points locally so the device can work offline. Upload batches keyed by activity and sequence; finalize only when expected points arrive. Process route, summaries and feed entries asynchronously.

```mermaid
graph LR
    n0["Device GPS"]
    n1["Local log"]
    n2["Activity API"]
    n3["Track storage"]
    n4["Processing workers"]
    n5["Activity DB"]
    n6["Social feed"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
```

**Tradeoffs:** Keep interactive GPS computations on-device; server-side corrections can replace provisional summaries. Dedupe retried batches, avoid putting every raw sample in the feed, and honor route privacy on every share.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/strava) · [Back to index](#question-index)

## Distributed Cache

**Medium** · Storage & search · Premium prompt · independent solution

**Question:** Provide GET/SET/DELETE with TTL and bounded memory using LRU-style eviction.

**Design target:** Plan for 1 TB and peak 100,000 requests per second, with reads and writes under 10 ms.

**Solution:** Route keys through a consistent-hash ring with virtual nodes. Each shard stores the value, expiry and approximate LRU metadata. Replicate shard leaders if availability demands it, and keep membership versioned to make rebalancing predictable.

```mermaid
graph LR
    n0["Client"]
    n1["Cache router"]
    n2["Shard leader"]
    n3["Replica"]
    n4["TTL/LRU eviction"]
    n5["Membership service"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n5 --> n1
```

**Tradeoffs:** Define whether SET success needs a replica acknowledgment and what stale reads are acceptable. Use jitter and request coalescing for stampedes. Read replication helps hot reads; it cannot distribute writes for one key without changing semantics.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-cache) · [Back to index](#question-index)

## Distributed Rate Limiter

**Medium** · Storage & search · Public breakdown

**Question:** Enforce configurable limits by user, API key or route and return 429 when exhausted.

**Design target:** Design for one million checks per second and less than 10 ms of added request latency.

**Solution:** Check a per-key token bucket at the gateway. Update refill and consumption atomically in a sharded store, and distribute versioned rules separately from decisions. When rejecting, include retry guidance if known.

```mermaid
graph LR
    n0["Client"]
    n1["API gateway"]
    n2["Backend"]
    n3["Token bucket store"]
    n4["Rule publisher"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n4 --> n1
```

**Tradeoffs:** A single exact global key can be a hotspot. Regional token allocations cut latency but may waste capacity or need bounded overshoot. Choose fail-open vs fail-closed by endpoint risk, not globally.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter) · [Back to index](#question-index)

## Online Auction

**Medium** · Commerce & inventory · Premium prompt · independent solution

**Question:** List items, bid against the current price and determine a winner at closing time.

**Design target:** Serialize accepted bids per auction; make the displayed price update shortly after commit.

**Solution:** Route bids by auction ID to an authoritative transaction or single writer. Validate bid amount and server time, append bid history and update top bid atomically. Publish committed changes to viewers and close via an idempotent job.

```mermaid
graph LR
    n0["Bidder"]
    n1["Bid API"]
    n2["Auction DB"]
    n3["Outbox"]
    n4["Live updates"]
    n5["Close scheduler"]
    n6["Viewer"]
    n7["Auction read API"]
    n8["Read cache"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n2
    n6 --> n7
    n7 --> n8
```

**Tradeoffs:** Treat receipt time and closing policy explicitly. Read projections may lag, but bid acceptance cannot. A hot auction is an unavoidable serial key; exploit independent auctions for scale and use backpressure for the hot one.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/online-auction) · [Back to index](#question-index)

## YouTube

**Medium** · Files & media · Public breakdown

**Question:** Upload large videos and play them smoothly across different devices and network speeds.

**Design target:** Support resumable uploads of tens of GB and usable playback on slow connections.

**Solution:** Upload directly and resumably to object storage. A durable workflow transcodes multiple renditions and packages HLS/DASH segments and a manifest. Mark playable only when required renditions exist. Serve playback through CDN.

```mermaid
graph LR
    n0["Uploader"]
    n1["Upload API"]
    n2["Metadata DB"]
    n3["Raw object store"]
    n4["Transcode workers"]
    n5["Rendition store"]
    n6["CDN"]
    n7["Viewer"]
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
```

**Tradeoffs:** A player picks renditions segment by segment; storing one raw video does not achieve adaptive streaming. Retry per rendition, expose processing state, clean up incomplete uploads and protect private playback URLs.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) · [Back to index](#question-index)

## Job Scheduler

**Medium** · Compute & scheduling · Premium prompt · independent solution

**Question:** Run immediate, scheduled and recurring jobs, and expose their execution status.

**Design target:** Target 10,000 runs per second, a start within two seconds of the due time, and at-least-once execution.

**Solution:** Store schedules and executions durably. A distributed dispatcher claims due rows in indexed time buckets, publishes execution IDs, and workers lease tasks and report outcomes. Create recurring executions with a unique (schedule, due time) ID.

```mermaid
graph LR
    n0["Client"]
    n1["Schedule API"]
    n2["Job DB"]
    n3["Due dispatcher"]
    n4["Work queue"]
    n5["Workers"]
    n0 --> n1
    n1 --> n2
    n3 --> n2
    n2 --> n4
    n4 --> n5
    n5 --> n2
```

**Tradeoffs:** Use a transaction/outbox between claim and enqueue. After lease expiry, retries mean at-least-once; make side effects idempotent or fence expired workers. Define time zones, missed runs and backfill behavior.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/job-scheduler) · [Back to index](#question-index)

## Facebook Live Comments

**Medium** · Feeds & realtime · Public breakdown

**Question:** Post comments on a livestream, load history and receive live updates.

**Design target:** Aim for under 200 ms from comment to display under typical conditions; isolate a viral stream.

**Solution:** Append comments to a durable stream keyed by video. Use cursor-based history reads and fan out live events via SSE gateways subscribed to relevant videos. Resume from the last observed event ID after a disconnect.

```mermaid
graph LR
    n0["Viewer"]
    n1["Comment API"]
    n2["Comment log"]
    n3["Pub/sub"]
    n4["SSE gateways"]
    n5["History API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n0
    n0 --> n5
    n5 --> n2
```

**Tradeoffs:** A viral stream can overwhelm gateways and viewers. Aggregate or sample the display, shard fan-out and use backpressure. Hand off from history to live using a watermark so events are neither skipped nor shown twice.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-live-comments) · [Back to index](#question-index)

## News Aggregator / Google News

**Medium** · Feeds & realtime · Premium prompt · independent solution

**Question:** Aggregate articles across publishers, show an infinite feed and link to the originals.

**Design target:** Aim for feed reads under 200 ms and new articles visible within 30 minutes.

**Solution:** Ingest authorized feeds, normalize article metadata and dedupe canonical URLs. Build time- and category-sorted projections, with ranking applied offline or on read depending on scope. Cache common feeds and use a snapshot or cursor for pagination.

```mermaid
graph LR
    n0["Publisher feeds"]
    n1["Ingest queue"]
    n2["Normalizer/dedupe"]
    n3["Article store"]
    n4["Feed builder"]
    n5["Feed cache"]
    n6["Reader"]
    n7["Feed API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n6 --> n7
    n7 --> n5
```

**Tradeoffs:** Track freshness separately from API latency. Breaking news spikes should mostly hit cached projections. Cluster syndicated copies without merging distinct stories, and keep publisher links and corrections current.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-news) · [Back to index](#question-index)

## Price Tracking Service

**Medium** · Data & analytics · Premium prompt · independent solution

**Question:** Show product price history and send alerts when prices cross a user threshold.

**Design target:** Track up to 500 million products; serve price history under 500 ms and send alerts within an hour.

**Solution:** Poll permitted provider feeds on an adaptive schedule. Normalize product, seller, currency and event time; store verified changes in a time-series table. Use change events to match threshold subscriptions and dedupe notifications.

```mermaid
graph LR
    n0["Approved feeds"]
    n1["Poll scheduler"]
    n2["Price ingest"]
    n3["History DB"]
    n4["Change stream"]
    n5["Threshold matcher"]
    n6["Notifications"]
    n7["User"]
    n8["Chart API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n4 --> n5
    n5 --> n6
    n7 --> n8
    n8 --> n3
```

**Tradeoffs:** Use product-keyed queues and tier freshness by demand. Treat client-provided observations as untrusted until corroborated. Compare old/new values to alert on crossings rather than every poll below threshold.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/camelcamelcamel) · [Back to index](#question-index)

## Notification System

**Medium** · Compute & scheduling · Premium prompt · independent solution

**Question:** Send transactional, scheduled and campaign notifications while honoring user preferences.

**Design target:** Plan for bursts of 5,000 sends per second; urgent notifications should arrive within five seconds.

**Solution:** Durably accept a request with an idempotency key, create tasks by channel, and isolate urgent traffic from campaign queues. Workers enforce preferences and provider limits, then update delivery status from callbacks.

```mermaid
graph LR
    n0["Producer"]
    n1["Notification API"]
    n2["Request DB"]
    n3["Outbox"]
    n4["Priority queues"]
    n5["Channel workers"]
    n6["Providers"]
    n7["Preferences DB"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n7 --> n5
```

**Tradeoffs:** Use a transactional outbox for accepted requests. Deduplication is scoped to recipient, channel and logical send; if a provider accepted a request but the reply was lost, provider idempotency or reconciliation is needed.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/notification-system) · [Back to index](#question-index)

## YouTube Top K

**Hard** · Data & analytics · Public breakdown

**Question:** Return the most-viewed videos for hour, day, month and all-time windows.

**Design target:** Return exact counts-based rankings quickly, with views reflected within one minute.

**Solution:** Put view events in a durable log. Repartition by video to aggregate counts, store per-window state and precompute ranked snapshots for a cheap top-K API. Keep checkpoints and an event replay path.

```mermaid
graph LR
    n0["View events"]
    n1["Durable stream"]
    n2["Per-video aggregates"]
    n3["Top-K reducer"]
    n4["Snapshot cache"]
    n5["Client"]
    n6["Rankings API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n6
    n6 --> n4
```

**Tradeoffs:** Define window boundaries and lateness. Merge local top K exactly only after all counts for each video are consolidated on one partition; otherwise sum across partitions first. For sliding windows, use time buckets or explain approximation/error bounds.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/top-k) · [Back to index](#question-index)

## Uber

**Hard** · Commerce & inventory · Public breakdown

**Question:** Estimate fares, request rides, match nearby drivers and track assignment.

**Design target:** Assign one driver per ride and one active offer per driver; match or fail within one minute.

**Solution:** Stream driver locations into a regional in-memory geo index with freshness timestamps. Queue ride requests during spikes; match candidates and use a conditional driver claim with expiry before offering a trip. Persist trip transitions durably.

```mermaid
graph LR
    n0["Driver app"]
    n1["Location API"]
    n2["Geo index"]
    n3["Rider app"]
    n4["Ride API"]
    n5["Ride queue"]
    n6["Matcher"]
    n7["Trip/claim DB"]
    n0 --> n1
    n1 --> n2
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n2
    n6 --> n7
    n6 --> n0
```

**Tradeoffs:** Driver GPS can be stale; widen search carefully and use travel time, not just distance. Acceptance must validate the latest offer/lease. Geo-shard at scale but handle cell-border searches and a city becoming hot.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/uber) · [Back to index](#question-index)

## Robinhood

**Hard** · Commerce & inventory · Premium prompt · independent solution

**Question:** Show live quotes and allow customers to submit, cancel and track securities orders.

**Design target:** Separate potentially droppable quote updates from durable and consistent order transitions.

**Solution:** Normalize market data and deliver subscribed symbols via connection gateways. Keep orders separate: durably create an idempotent order, reserve funds as needed, route to a broker and apply execution reports to the order/position ledger.

```mermaid
graph LR
    n0["Market feed"]
    n1["Quote normalizer"]
    n2["Streaming gateway"]
    n3["App"]
    n4["Order API"]
    n5["Order DB"]
    n6["Broker"]
    n7["Execution handler"]
    n8["Ledger"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
    n7 --> n8
```

**Tradeoffs:** Coalesce quote updates for slow clients; orders are not lossy. Use unique execution IDs for partial fills, do not report canceled before the broker confirms, and reconcile timeout/duplicate/late results.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/robinhood) · [Back to index](#question-index)

## Google Docs

**Hard** · Feeds & realtime · Premium prompt · independent solution

**Question:** Create documents, edit them concurrently, and show live edits, presence and cursors.

**Design target:** Keep concurrent edits consistent and visible in real time for a shared plain-text document.

**Solution:** Assign an authoritative order per document and send live edits through WebSockets. Use operational transformation (OT) to rebase edits against the latest revision, or choose a CRDT if offline/multi-writer behavior justifies its metadata. Persist edits and periodic snapshots.

```mermaid
graph LR
    n0["Editors"]
    n1["WebSocket gateway"]
    n2["Document owner"]
    n3["Operation log"]
    n4["Other editors"]
    n5["Snapshot worker"]
    n6["Snapshot store"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n2 --> n4
    n3 --> n5
    n5 --> n6
```

**Tradeoffs:** Presence is ephemeral; edits are durable. On reconnect load a snapshot and replay the missing suffix, then rebase pending edits. Fence a failed document owner, and bound history through compacted snapshots.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-docs) · [Back to index](#question-index)

## Web Crawler

**Hard** · Storage & search · Public breakdown

**Question:** Design a bounded, permission-respecting crawler that fetches web pages and records discovered links.

**Design target:** Respect published crawl rules and host limits, and resume after interruption without losing allowed work.

**Solution:** Keep a durable URL frontier with domain-aware scheduling. Check crawl policy before fetching, save allowed content to object storage, and normalize and dedupe links before returning them to the frontier.

```mermaid
graph LR
    n0["Approved seeds"]
    n1["URL frontier"]
    n2["Crawl policy"]
    n3["Fetch workers"]
    n4["Object storage"]
    n5["Link dedupe"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n5 --> n1
```

**Tradeoffs:** Robots rules, per-host quotas and retry backoff are required boundaries, not performance knobs to bypass. Isolate slow hosts; a Bloom filter is only a precheck if skipping unseen pages is unacceptable.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler) · [Back to index](#question-index)

## Ad Click Aggregator

**Hard** · Data & analytics · Public breakdown

**Question:** Redirect ad clicks reliably and let advertisers query minute-level counts.

**Design target:** Handle 10,000 peak clicks per second with accurate counts and sub-second advertiser queries.

**Solution:** In the redirect path, capture an event with a stable impression/click ID and durably publish it. Use a stream processor to dedupe and aggregate by ad and minute, then write aggregates to an OLAP store for advertiser queries.

```mermaid
graph LR
    n0["Browser"]
    n1["Redirect service"]
    n2["Landing page"]
    n3["Durable click log"]
    n4["Window processor"]
    n5["OLAP store"]
    n6["Advertiser"]
    n7["Metrics API"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n3 --> n4
    n4 --> n5
    n6 --> n7
    n7 --> n5
```

**Tradeoffs:** Choose whether analytics loss or redirect latency matters more if the event sink is unavailable. Replays must not double-bill: use checkpoints plus idempotent/upsert sinks, and correct late data with event-time windows.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) · [Back to index](#question-index)

## Facebook Post Search

**Hard** · Storage & search · Public breakdown

**Question:** Create and like posts; search by keyword sorted by relevance signals such as recency or likes.

**Design target:** Keep median search under 500 ms and make new posts searchable within one minute.

**Solution:** Store source-of-truth posts and engagement separately, then build inverted indexes over public or permission-filterable fields. Index writes and batched like changes asynchronously; query across shards and merge shard candidates.

```mermaid
graph LR
    n0["Author"]
    n1["Posts/likes API"]
    n2["Source DB"]
    n3["Change stream"]
    n4["Indexer"]
    n5["Search shards"]
    n6["Reader"]
    n7["Search API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n6 --> n7
    n7 --> n5
```

**Tradeoffs:** Precomputed popularity speeds reads but can lag. For phrase queries use positions or shingles. Ensure stale replicas and query caches cannot disclose posts whose access rights have changed.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/fb-post-search) · [Back to index](#question-index)

## Payment System / Stripe

**Hard** · Commerce & inventory · Premium prompt · independent solution

**Question:** Create payment requests, accept card payments and report status without moving money twice.

**Design target:** Design for 10,000 peak transactions per second with no duplicate charges or lost ledger events.

**Solution:** Use tokenized cards and a payment intent with a merchant-scoped idempotency key. Drive processor calls through a durable state machine. Consume signed callbacks and post balanced, auditable ledger entries with stable transaction IDs.

```mermaid
graph LR
    n0["Merchant"]
    n1["Payments API"]
    n2["Intent DB"]
    n3["Payment worker"]
    n4["Card processor"]
    n5["Callback handler"]
    n6["Ledger"]
    n7["Merchant webhook"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n5 --> n7
```

**Tradeoffs:** Timeout is not failure: reconcile before retrying an ambiguous charge. Store accounting entries append-only, dedupe callbacks, and send merchant webhooks via an outbox. Never claim global exactly-once delivery.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/payment-system) · [Back to index](#question-index)

## Metrics Monitoring

**Hard** · Data & analytics · Premium prompt · independent solution

**Question:** Ingest service metrics, run dashboards and alert against threshold rules.

**Design target:** Ingest five million points per second and alert within one minute of metric emission.

**Solution:** Batch metrics at collectors; partition the ingestion stream by series. Store recent raw points and older rollups in a time-series store. Query by label and resolution, and evaluate alerts independently with state and notification dedupe.

```mermaid
graph LR
    n0["Services"]
    n1["Collectors"]
    n2["Ingest stream"]
    n3["TSDB/rollups"]
    n4["Dashboard"]
    n5["Query API"]
    n6["Rule evaluator"]
    n7["Notifications"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n4 --> n5
    n5 --> n3
    n3 --> n6
    n6 --> n7
```

**Tradeoffs:** Enforce per-tenant cardinality limits so unbounded user IDs do not exhaust indexes. Preserve counter semantics across resets, and keep alerting robust when dashboards or the ingest path lag.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/metrics-monitoring) · [Back to index](#question-index)

## Online Chess

**Hard** · Feeds & realtime · Premium prompt · independent solution

**Question:** Match by skill, play real-time games and view rankings.

**Design target:** Plan for 500,000 concurrent games and an authoritative clock for each game.

**Solution:** Queue players by skill and claim both atomically for a game. Route players to a game owner via WebSockets. Validate moves and run clocks on the server, persist moves with sequence numbers, then update ratings and leaderboards after the final result.

```mermaid
graph LR
    n0["Players"]
    n1["Matchmaker"]
    n2["Match DB"]
    n3["WebSocket gateway"]
    n4["Game owner"]
    n5["Move log"]
    n6["Results processor"]
    n7["Leaderboard"]
    n0 --> n1
    n1 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
    n6 --> n7
```

**Tradeoffs:** A player may only be in one active match. Reconnect from authoritative moves and clock state; any lag compensation needs a stated limit. Make result processing idempotent to avoid double rating updates.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/online-chess) · [Back to index](#question-index)

## ChatGPT

**Hard** · Compute & scheduling · Premium prompt · independent solution

**Question:** Accept prompts, stream generated replies and resume conversations with history.

**Design target:** Keep time to first token low; carry context across turns and handle interrupted streams.

**Solution:** Persist a conversation and idempotent generation run. Schedule runs onto GPU workers with backpressure and quotas; stream token chunks via SSE, include sequence IDs and persist final messages. Rebuild the prompt from recent turns plus summaries or retrieved history.

```mermaid
graph LR
    n0["Client"]
    n1["Chat API"]
    n2["Conversation DB"]
    n3["Run queue"]
    n4["GPU scheduler"]
    n5["GPU workers"]
    n6["Stream buffer"]
    n7["SSE gateway"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
    n7 --> n0
```

**Tradeoffs:** Separate time to first token from tokens per second. Resume an existing stream where buffered, rather than rerunning the prompt; make cancellation reclaim compute. Budget KV cache and use fair scheduling to protect latency.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/chatgpt) · [Back to index](#question-index)

## Flash Sale

**Hard** · Commerce & inventory · Premium prompt · independent solution

**Question:** Let customers see a limited item, reserve a unit briefly and pay without overselling.

**Design target:** Use 10,000 units with many millions of arrivals as the stress case; inventory must never go negative.

**Solution:** Absorb browsing at the edge and meter purchases through a waiting room. On admission, atomically decrement available inventory and create a short hold. Confirm only once against a valid hold, and release expired inventory exactly once.

```mermaid
graph LR
    n0["Buyer"]
    n1["CDN"]
    n2["Waiting room"]
    n3["Reservation API"]
    n4["Stock/hold DB"]
    n5["Payment provider"]
    n6["Expiry worker"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n6 --> n4
```

**Tradeoffs:** Purchase and expiry must race through a single authoritative state change. Shard a finite stock pool into bounded allocations if a single SKU bottlenecks; define fairness at admission and reconcile late payment by policy.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/flash-sale) · [Back to index](#question-index)

## Food Review App

**Medium** · Storage & search · Practice listing · independent scope and solution

**Question:** Practice assumption: find restaurants, view ratings and submit reviews.

**Practice target:** Prioritize fast location search; state how quickly review edits should change the displayed rating.

**Solution:** Use a review database as authority, a geo/text index for discovery and a rating projection for cheap reads. Enforce a per-user/restaurant uniqueness rule if desired; moderate before publishing visible review content.

```mermaid
graph LR
    n0["Reviewer"]
    n1["Review API"]
    n2["Review DB"]
    n3["Rating projector"]
    n4["Search index"]
    n5["Diner"]
    n6["Discovery API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n6
    n6 --> n4
```

**Tradeoffs:** Separate moderation status from aggregate rating updates. When a review changes or is deleted, emit a versioned event; a rebuild should reproduce the same projection.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview) · [Back to index](#question-index)

## Game Leaderboard

**Medium** · Data & analytics · Practice listing · independent scope and solution

**Question:** Practice assumption: submit results, see top players and find a player’s seasonal rank.

**Practice target:** Decide whether personal rank must be exact and how soon it should reflect a completed match.

**Solution:** Accept only validated game results and dedupe by match ID. Keep authoritative season scores and update a sorted read model keyed by season. Define a deterministic tie-break and freeze completed seasons.

```mermaid
graph LR
    n0["Game server"]
    n1["Score API"]
    n2["Score DB"]
    n3["Rank updater"]
    n4["Sorted index"]
    n5["Player"]
    n6["Rank API"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n5 --> n6
    n6 --> n4
```

**Tradeoffs:** Native sorted sets work until memory or a single season key dominates. Shard scores and merge top K; exact personal rank across shards needs cross-shard counts or a separately materialized rank.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview) · [Back to index](#question-index)

## Donations Website

**Hard** · Commerce & inventory · Practice listing · independent scope and solution

**Question:** Practice assumption: create campaigns, accept donations and show fundraising totals.

**Practice target:** Never double-count money; separate the ledger from an eventually consistent public total.

**Solution:** Create a donation intent and use a hosted processor for payment. Confirm via signed processor events; write auditable donation entries and update campaign totals asynchronously. Send receipts from a durable outbox.

```mermaid
graph LR
    n0["Donor"]
    n1["Donation API"]
    n2["Donation DB"]
    n3["Payment processor"]
    n4["Callback handler"]
    n5["Ledger"]
    n6["Totals projector"]
    n7["Campaign page"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n6 --> n7
```

**Tradeoffs:** The number on the campaign page can lag; the payment ledger cannot. Dedupe webhooks and handle refunds and chargebacks as reversals. Keep payouts, if in scope, a distinct reconciled workflow.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview) · [Back to index](#question-index)

## GitHub Actions

**Hard** · Compute & scheduling · Practice listing · independent scope and solution

**Question:** Practice assumption: trigger CI runs, execute dependency-ordered jobs and return logs/artifacts.

**Practice target:** Prefer tenant isolation and reliable completion over immediate starts during demand spikes.

**Solution:** Validate a repository event and persist a workflow run. Schedule DAG-ready jobs, hand them to leased isolated runners, and store logs/artifacts separately. Update dependents only when the correct attempt reaches a terminal state.

```mermaid
graph LR
    n0["Repo event"]
    n1["Workflow API"]
    n2["Run DB"]
    n3["DAG scheduler"]
    n4["Job queue"]
    n5["Isolated runners"]
    n6["Log/artifact store"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
    n5 --> n6
    n5 --> n2
```

**Tradeoffs:** Use short-lived, scoped credentials, especially for untrusted forks. Define cancellation, reruns, job timeouts and tenant quotas. Fence expired runner leases so stale workers cannot finalize a replacement attempt.

[Hello Interview source](https://www.hellointerview.com/learn/system-design/problem-breakdowns/overview) · [Back to index](#question-index)
