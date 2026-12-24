# Changelog

All notable changes to the `fopost` crate are documented here.

## Unreleased

### Added

- `Platform::LinkedinPage`.
- `designs()` (scope `posts`): `list`, `create`, `get`, `update`, `delete`, `versions`,
  `restore_version`, `duplicate`, `export`, `bulk`, `posts`, `text_to_slides` and `from_post`.
  The editor document travels as `DesignDocument`, a thin wrapper over `serde_json::Value`.
  `update` and `restore_version` answer `DesignSaved`, the design plus the version saved, if any.
  `text_to_slides` answers a `SlideOutline` and saves nothing.
- `fonts()` (scope `posts`): `list` answers the shipped library and the workspace's uploads,
  `upload` sends one font file from bytes or a path (`MediaFile`, feature `multipart`) with
  optional `FontUpload` family, weight and style, and `delete` removes an upload.
- `video_edits()` (scope `posts`): `ops`, `list`, `create` and `get`. An edit is a list of
  `VideoEditOperation { op, params }` and runs in the background; poll `get` until `status`
  is `succeeded` or `failed`.
- `media().generate_alt_text(id)` generates alt text and tags for an image and saves them on
  the file (`POST /media/{id}/alt-text`).

- `inbox().resolve(&ResolveInbox)` resolves every unanswered item of one type
  (`POST /inbox/resolve`), optionally only on some accounts or only items dated before
  `before`, and returns how many changed. Nothing reaches a platform.
- The inbox lists (`list`, `threads`, `conversations`) filter by `status` (`InboxStatus`:
  `Unanswered`, `Replied`, `Resolved`) and `since`, and narrow to one or more accounts:
  `account(id)` adds one, `accounts(ids)` adds several, sent comma-separated as `account_id`.
- `inbox().repost`, `unrepost`, `bookmark` and `unbookmark` act on an X item where
  `can_repost` or `can_bookmark` is true, and `InboxItem` gains `reposted`, `bookmarked`,
  `can_repost` and `can_bookmark`. `accounts().follow_x_user(id, user_id)` and
  `unfollow_x_user` follow by numeric X user id and answer an `XFollowResult`.
  `inbox().get_x_post(post_id, account_id)` and `search_x_posts(&XSearchParams)` read X
  live as `XPost` and page with `meta.next_token`. Every one of these is an X API call
  metered to the workspace; a `402 platform_balance_spent` means X's own balance is empty.
  An X account connected before this release answers `409 reconnect_required` for repost,
  bookmark and follow until it is reconnected, because the grant now asks for bookmark and
  follow permissions.
- Ads tracking on `ads()` (scope `ads` only): `pixels`, `create_pixel`, `pixel`,
  `update_pixel`, `share_pixel`, `pixel_stats` and `event_match_quality` manage the pixels on
  an ad account, `custom_conversions`, `create_custom_conversion`, `custom_conversion`,
  `update_custom_conversion` and `delete_custom_conversion` the custom conversions, and
  `conversion_batches` reads stored conversion batches with hashed identifiers only.
- `send_conversions(&UploadConversions, idempotency_key)` sends through
  `POST /ads/conversions/events` with the required `Idempotency-Key` header; a repeat answers
  the stored batch with `replayed: true`.
- `ConversionEvent` gains `event_id`, `action_source` (`ActionSource`), `source_url`,
  `external_id`, `client_ip_address`, `client_user_agent`, `click_id`, `browser_id` and
  `content_ids`, with builders for each.

### Changed

- `posts().validate_import` and `posts().commit_import` take an `accounts: &[&str]` argument
  (account ids or platform names), sent comma-separated and applied to every CSV row whose
  own `accounts` cell is empty. Pass `&[]` to send none.
- `upload_conversions` returns `ConversionUploadResult` (`id`, `accepted`, `event_count`,
  `replayed`) instead of the bare accepted count. `ConversionsAccepted` is a deprecated alias
  of the new type.

### Removed

- `platform`, `state` and `q` on `ListInbox`, `ListInboxThreads` and
  `ListInboxConversations` (with their `platform`, `state` and `search` builders), and
  `InboxSort::Unanswered`. The API no longer accepts them on the inbox lists; use `status` and
  `account`. `account_id: Option<String>` is now `account_ids: Vec<String>`.
- `blog()` and the retired `/v1/blog/*` endpoints it wrapped (settings, website secret and
  test, destinations, keywords, articles), with every `Blog*` model and parameter type and the
  `WebhookEvent::ArticlePublished` and `WebhookEvent::ArticleTest` variants. Articles are
  ordinary posts now; `blogs()` (remote articles on a connected site) is unchanged.
- On `ads()`: the account tree (`tree`), the campaign, ad set and network ad calls
  (`create_campaign`, `campaign`, `update_campaign`, `delete_campaign`, `duplicate_campaign`,
  `create_ad_set`, `ad_set`, `update_ad_set`, `delete_ad_set`, `duplicate_ad_set`,
  `create_network_ad`, `network_ad`, `update_network_ad`, `delete_network_ad`,
  `duplicate_network_ad`), the creative library (`creatives`, `create_creative`, `creative`,
  `delete_creative`), product catalogs with their products, feeds and product sets, and the Ad
  Library (`library`), with their models. The API no longer serves these endpoints. Boosts,
  standalone ads (`/ads/{id}`), `set_statuses`, audiences, lead forms and insights are
  unchanged, and `CreateAd` still takes `product_set_id` for the `Sales` goal.
- On `google_ads()`: keywords, keyword ideas and metrics, search terms, negative keyword lists,
  assets, Performance Max asset groups, recommendations and the optimization score, with their
  models. Bid strategies, the ad schedule, Local Services leads, conversions and `query` are
  unchanged.
- `ads().providers()` no longer reports the `creatives`, `catalogs`, `adLibrary` and
  `smartPlus` capabilities.

## 0.4.0 - 2026-10-18

### Added

- `client.queue()` wraps the posting queue: `slots`, `create_slot`, `update_slot`,
  `delete_slot`, `next` and `preview`. `CreatePost::queue()` and `UpdatePost::queue()` send
  `schedule: "queue"` so the API picks the next free slot (`PostSchedule`). A changed or
  deleted slot answers with the queued posts it moved (`QueueMove`).
- `client.connect_sessions()` mints and reads hosted connect links (`create`, `get`);
  `CreateConnectSession` carries the end user's id, the networks offered, a redirect URL and
  `ConnectBranding`. The hosted `url` is present on creation only.
- `client.logs()` reads the request log (`GET /logs`) with every filter the API takes; the
  page carries `meta.next_cursor` (pass it back as `before`) and a `summary` of the window.
- `posts().unpublish` takes a live post down from every network and reports each
  `PlatformRemoval`; `PostStatus::Unpublished`.
- `webhooks().deliveries`, `delivery` and `redeliver` read the delivery log and queue a
  delivery again; `WebhookDeliveryDetail` carries the body exactly as it was sent.
- `automations().versions`, `version` and `restore_version` read and restore saved graph
  versions (`AutomationVersion`, `AutomationVersionDetail`, `WorkflowGraph`).
- `analytics().inbox` reads `GET /analytics/inbox`: totals, deltas, the daily series, volume
  by platform, type and account, response-time buckets and the weekday-hour heatmap.

### Fixed

- `accounts().delete_discord_message` now returns `()`: the API answers 204 with no body,
  so decoding a `DiscordAck` always failed.


### Added

- `accounts().reddit_subreddits`, `reddit_subreddit_rules`, `reddit_flairs` and
  `set_reddit_default_subreddit` read a Reddit account's destinations and pick its default;
  `validate().subreddit` checks a subreddit before posting, and `inbox().vote` casts a vote
  with `direction` `up`, `down` or `none` to take an earlier vote back. A flair id is valid
  only in the subreddit it came from.
- `client.blogs()` wraps the blogs, articles and products a connected site already owns,
  addressed by the platform's own ids (`list_blogs`, `list_articles`, `get_article`,
  `create_article`, `update_article`, `delete_article`, `list_products`,
  `update_product`). `update_article` edits the live article in place and never creates a
  second post. Reads need `posts`; writes to the site need `publish` as well.
- `blog().suggest_seeds(workspace_id, &SuggestBlogSeeds)` suggests about 10 search terms
  from the blog goal and topics (needs `ai`, 402 on an empty balance), and
  `blog().submit_article` moves a draft, failed or rejected article to `in_review` (needs
  `posts`, 409 otherwise).
- `BlogSettings` gains `goal` (`BlogGoal`), `focus_topics`, `avoid_topics` and `plan_run`
  (`BlogPlanRun` with a `BlogPlanRunStatus`); `UpdateBlogSettings` gains `goal`,
  `focus_topics` and `avoid_topics`. `BlogKeyword::fit_reason` says why a keyword serves the
  goal.
- `BlogArticleStatus::InReview`.
- `client.blog()` wraps the Blog tag: settings and the website secret, keyword planning,
  and the article lifecycle (`request_article`, `get_article`, `update_article`,
  `regenerate_article`, `publish_article`, `reject_article`, `delete_article`).
- `verify_webhook` and `WebhookSignature` check a delivery's signature in constant time,
  preferring the timestamped `X-FoPost-Signature-256` header and refusing a delivery more
  than five minutes from the clock; `sign_webhook` produces the same signature for tests.
- `media().limits(workspace_id)` reads `GET /media/limits`: the per-file ceiling by any
  route, the multipart ceiling, the connected-account tier and the next one, and the
  allowed content types.
- `PresignUpload` carries `folder_id`, `origin`, `brand_role`, `brand_voice_id` and
  `person_consent`; `PresignedUpload` gains `max_file_bytes`. Presign accepts sizes up to
  5 GB.
- `media().upload_direct_with(input, source)` streams a `FileSource::Path` from disk
  through the presigned PUT instead of holding the file in memory.
- `posts().create_with_files` and `posts().update_with_files` attach up to five
  `MediaFile`s to a post's first content block, as one multipart request when every file
  fits the multipart ceiling and through direct upload otherwise.
- `ApiError::is_file_too_large()` and `ApiError::max_file_bytes()` read a 413
  `file_too_large`.

### Changed

- `client.blog()` matches the live API contract: the workspace travels as `workspace_id` on
  the query string, single objects decode bare and lists from `{data}`, and every response
  model reads snake_case. `BlogWebsiteTest` now carries `http_status` (what the website
  answered) instead of `ok`, `status` and `error`; a failed test is still an `Error::Api`
  with status 502 and `http_status` in its body.
- `blog().plan_keywords` no longer fills the calendar: results land as `suggested`
  keywords, and setting one to `planned` with `update_keyword` picks it and gives it the
  next free date.
- `blog().publish_article` and a `publish_at` on `update_article` need an article in
  review (or already scheduled or failed); a draft answers 409 until it is submitted.
- `BlogSettings::review_hold_days` is now the number of days before its planned date that
  a picked keyword starts being written.
- Direct upload no longer has a 50 MB ceiling; the account's limit applies.

### Removed

- **Breaking:** `BlogSettings::auto_publish`, `UpdateBlogSettings::auto_publish` and its
  builder method. Every article now goes through `submit_article` before it publishes.
