<a href="https://handlehaul.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/handlehaul/handlehaul-mcp/main/.github/assets/logo-on-dark.png"><img src="https://raw.githubusercontent.com/handlehaul/handlehaul-mcp/main/.github/assets/logo.png" alt="HandleHaul" width="233" height="48"></picture></a>

# HandleHaul: social media data MCP server

**Instagram & TikTok MCP server, hosted by HandleHaul, for public social media data, with YouTube, Reddit, X, Telegram, Bluesky, Pinterest, Threads, Twitch, Snapchat, Facebook, SoundCloud and Linktree in beta.** Connect Claude, Cursor, VS Code Copilot, Windsurf, n8n or any MCP client and ask in plain words. The assistant calls HandleHaul's 94 read-only tools and answers from live public data: creator profiles, posts, reels, long-form videos, view and engagement counts, post insights, comments, likers, stories, Add Yours stickers, hashtags, sounds, search, TikTok and YouTube transcripts, followers and following in Instagram's real newest-first order, plus YouTube channels and videos, Reddit subreddits and threads, X profiles and posts, Telegram channel posts, Bluesky profiles, Pinterest pins, Threads profiles and posts, Twitch channels and videos, Snapchat profiles and Spotlight videos, Facebook Pages, SoundCloud profiles and Linktree pages.

Instagram and TikTok are generally available. The beta platforms use the same key, the same response envelope and the same credits; beta means the tools and fields are stable enough to build on, and fields may still be added.

- **URL:** `https://api.handlehaul.com/mcp` (streamable HTTP, stateless; nothing to install or run)
- **Auth:** `X-Api-Key: hh_live_…` header, or `Authorization: Bearer hh_live_…`. Get a key at <https://api.handlehaul.com/signup>.
- **Sandbox:** an `hh_test_…` key returns sample data at no cost, so you can test the setup first.
- **Price:** each tool call is one API call, billed like the REST call behind it: 1 credit per successful call (one page of a list), on every platform. A username that has to be looked up adds 1 credit, so numeric ids are cheaper. Cache hits and errors are free. Plans, or pay as you go from $20 at $2.50 per 1,000 calls with no plan needed; credits are kept until used. See <https://handlehaul.com/pricing>.
- **Public data only.** Private accounts answer `403 private_account`, free.
- **Docs:** <https://api.handlehaul.com/docs/mcp> (Markdown: [`/docs/mcp.md`](https://api.handlehaul.com/docs/mcp.md)) · REST API: <https://api.handlehaul.com/docs> · Status: <https://api.handlehaul.com/status>

Ask things like:

> *"Which of @natgeo's last 12 reels got the most views, and how does that compare with its follower count?"* · *"Pull TikToks under #coldbrew and rank them by views"* · *"Get the transcript of this TikTok and turn it into a 30-second script"* · *"Show the 10 newest followers of @nasa"* · *"Summarise this YouTube video from its transcript"* · *"What are the top posts in r/espresso this week?"*

This repository holds the setup guide and the registry metadata ([`server.json`](server.json)). The server itself is hosted by HandleHaul; nothing here needs to run.

## Try it on Glama

HandleHaul is listed on Glama: browse the tools and test the server in the MCP Inspector without installing anything: <https://glama.ai/mcp/connectors/com.handlehaul/social-data>

## Setup

In every snippet, `HANDLEHAUL_API_KEY` is your key. Keep it in an environment variable or your client's secret store, never in a committed file.

### Claude Code

```bash
claude mcp add --transport http handlehaul https://api.handlehaul.com/mcp \
  --header "X-Api-Key: $HANDLEHAUL_API_KEY" --scope user
```

`--scope user` makes it available in every project. To share it with a team, commit `.mcp.json` and let each person set `HANDLEHAUL_API_KEY`:

```json
{
  "mcpServers": {
    "handlehaul": {
      "type": "http",
      "url": "https://api.handlehaul.com/mcp",
      "headers": { "X-Api-Key": "${HANDLEHAUL_API_KEY}" }
    }
  }
}
```

Type `/mcp` in Claude Code to check the connection.

### Claude Desktop

`claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`), then restart Claude Desktop. This uses the open-source [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge and needs Node.js:

```json
{
  "mcpServers": {
    "handlehaul": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.handlehaul.com/mcp", "--header", "X-Api-Key:${HANDLEHAUL_API_KEY}"],
      "env": { "HANDLEHAUL_API_KEY": "hh_live_your_key" }
    }
  }
}
```

On plans that offer request headers on custom connectors: Settings → Connectors → **Add custom connector**, URL `https://api.handlehaul.com/mcp`, authentication **No sign-in**, request header `x-api-key` with your key.

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "handlehaul": {
      "url": "https://api.handlehaul.com/mcp",
      "headers": { "X-Api-Key": "${env:HANDLEHAUL_API_KEY}" }
    }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`. VS Code asks for the key once and stores it securely:

```json
{
  "inputs": [
    { "type": "promptString", "id": "handlehaul-key", "description": "HandleHaul API key", "password": true }
  ],
  "servers": {
    "handlehaul": {
      "type": "http",
      "url": "https://api.handlehaul.com/mcp",
      "headers": { "X-Api-Key": "${input:handlehaul-key}" }
    }
  }
}
```

Open Copilot Chat in **Agent** mode and pick the HandleHaul tools.

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "handlehaul": {
      "serverUrl": "https://api.handlehaul.com/mcp",
      "headers": { "X-Api-Key": "${env:HANDLEHAUL_API_KEY}" }
    }
  }
}
```

### n8n

In an **AI Agent** workflow, add an **MCP Client Tool** node to the agent's tools:

| Field | Value |
|---|---|
| Endpoint | `https://api.handlehaul.com/mcp` |
| Server Transport | HTTP Streamable |
| Authentication | Header Auth |
| Credential: Name | `X-Api-Key` |
| Credential: Value | your `hh_live_…` key |
| Tools to Include | All, or pick the ones the workflow needs |

The agent can then answer prompts like *"List the 25 newest followers of @nasa"*. For fixed, non-AI steps, an **HTTP Request** node calling the REST API (`https://api.handlehaul.com/v1/instagram/...`, `/v1/tiktok/...`, `/v1/youtube/...` and so on, with the same `X-Api-Key` header) is cheaper and more predictable.

### OpenAI Codex, Gemini CLI and others

```toml
# ~/.codex/config.toml
[mcp_servers.handlehaul]
url = "https://api.handlehaul.com/mcp"
bearer_token_env_var = "HANDLEHAUL_API_KEY"
```

```bash
gemini mcp add --transport http --header "X-Api-Key: $HANDLEHAUL_API_KEY" -s user handlehaul https://api.handlehaul.com/mcp
```

Any other client: streamable HTTP transport, URL `https://api.handlehaul.com/mcp`, one header (`X-Api-Key` or `Authorization: Bearer`). The server is stateless: every request is a plain JSON-RPC `POST`, with no session and no SSE stream to hold open.

## Tools

All tools are read-only and cover public accounts only. Every answer carries `meta.credits_charged` and `meta.credits_remaining`, so the assistant can tell you what a question cost. Lists come in pages: the assistant passes `pagination.next_cursor` back as `cursor`, and each page is billed, so ask for what you need ("the first page", "the 50 most recent").

### Instagram: accounts

| Tool | What it returns | Credits |
|---|---|---|
| `get_profile` | Public profile for a username or numeric id: name, bio, link, category, verified and private flags, follower / following / post counts, picture and the numeric user id. | 1 |
| `get_following` | Accounts an account follows, in Instagram's real newest-first order (position 1 = most recent follow), about 200 per page. | 1 / page |
| `get_followers` | Accounts that follow an account, newest follower first, up to 25 per page. | 1 / page |
| `search_users` | Find accounts by name or username (up to about 40 results). | 1 |
| `get_account_details` | When an account joined (month and year), its country and how many times it changed username. | 1 |
| `get_similar_accounts` | Accounts Instagram considers similar (up to about 80). With `with_posts: true`, up to 30, each with thumbnails of its latest posts and why Instagram suggests it, same price. | 1 |
| `search_following` | Search the accounts an account follows by username or name, without paging the whole list ("does @a follow @b?"). | 1 / page |

### Instagram: posts, reels and comments

| Tool | What it returns | Credits |
|---|---|---|
| `get_posts` | Posts, newest first, about 12 per page: shortcode, URL, date, type, caption, like / comment / view counts. | 1 / page |
| `get_reels` | Reels, newest first (`sort: recent`) or most viewed (`sort: views`), with view counts and video URLs. | 1 / page |
| `get_tagged_posts` | Posts the account is tagged in. | 1 / page |
| `get_reposts` | Posts the account reposted. | 1 / page |
| `get_longform_videos` | Long-form videos from the profile's Features tab (separate from posts and reels): title, duration, counts and video URL. Most accounts have none. | 1 / page |
| `get_post` | One post or reel by shortcode, id or URL: caption, date, counts, media, owner, location and audio. | 1 |
| `get_post_stats` | Like, comment and view counts for 1 to 20 posts in one call. | 1 |
| `get_post_insights` | Public insight fields of one post: like and comment counts, media type, creation time, and whether it has run as a boosted ad. | 1 |
| `get_comments` | Comments on a post, top first, newest first or verified accounts first, about 15 per page. | 1 / page |
| `get_comment_replies` | Replies to a comment. | 1 / page |
| `get_comment_likers` | Accounts that liked a comment. | 1 / page |
| `get_post_likers` | Accounts that liked a post, about 100 per page. | 1 / page |
| `get_all_post_likers` | Accounts that liked a post, in one call: Instagram returns at most about 100 (up to about 200 on some posts), not the whole list on popular posts. `meta.truncated` says whether the list is partial (null when the post hides its like count). | 1 |
| `search_posts` | Posts and reels for a keyword, as Instagram ranks them in its top search results, about 10 per page. | 1 / page |
| `get_post_embed` | Embed data (oEmbed) for a post or reel URL: author, media id, thumbnail and embed HTML; also resolves instagram.com/s/ share links. | 1 |

### Instagram: stories, highlights and Add Yours

| Tool | What it returns | Credits |
|---|---|---|
| `get_stories` | Stories posted in the last 24 hours, with media URLs and expiry times. | 1 |
| `get_story` | One story by numeric id. | 1 |
| `get_highlights` | Story highlights (id, title, item count, cover). | 1 |
| `get_highlight_stories` | The stories inside one highlight. | 1 / page |
| `get_add_yours_template` | An Add Yours sticker template (its id is `add_yours.template_id` on a story): who started it, its prompt and when. | 1 |
| `get_add_yours_participants` | Accounts whose live story uses an Add Yours template. | 1 / page |
| `get_add_yours_stories` | The Add Yours stories of up to 20 participants in one call. | 1 |

### Instagram: hashtags, places and audio

| Tool | What it returns | Credits |
|---|---|---|
| `search_hashtags` | Hashtags matching a word, with post counts. | 1 |
| `get_hashtag` | One hashtag and its post count. | 1 |
| `get_hashtag_posts` | Top posts for a hashtag. | 1 / page |
| `search_places` | Places by name, or near a point with `lat` and `lng`. | 1 |
| `get_place` | One place: name, category, address, city, coordinates, phone and website. | 1 |
| `get_place_posts` | Top or most recent posts tagged at a place. | 1 / page |
| `search_audio` | Songs and original audio used in Reels. | 1 |
| `get_trending_audio` | Audio trending on Reels right now. | 1 / page |
| `get_audio` | One song or original audio: title, artist, duration and how many reels use it. | 1 |
| `get_audio_reels` | Reels that use a given audio. | 1 / page |

### TikTok

| Tool | What it returns | Credits |
|---|---|---|
| `tiktok_get_profile` | Public profile for a handle, numeric id or secUid: nickname, bio, link, region, verified and private flags, follower / following / like / video counts, ids. | 1 |
| `tiktok_get_posts` | Videos and photo posts, newest first, about 16 per page, with view / like / comment / share / save counts, music and hashtags. | 1 / page |
| `tiktok_get_reposts` | Videos the account reposted, up to 30 per page. | 1 / page |
| `tiktok_get_liked` | Videos the account liked (when its liked list is public). | 1 / page |
| `tiktok_get_followers` | Followers, about 30 per page, each with follower and video counts. | 1 / page |
| `tiktok_get_following` | Accounts the account follows, about 30 per page. | 1 / page |
| `tiktok_get_playlists` | Public playlists: id, name, video count and cover. | 1 / page |
| `tiktok_get_stories` | Stories the account has up right now. | 1 |
| `tiktok_get_suggested` | Accounts TikTok suggests alongside this one (up to about 30, one page). | 1 |
| `tiktok_get_post` | One video or photo post by id or URL: caption, date, duration, media, counts, author, music, hashtags, whether it has captions. | 1 |
| `tiktok_get_comments` | Top-level comments in TikTok's order, about 20 per page, with like and reply counts. | 1 / page |
| `tiktok_get_comment_replies` | Replies to a comment. | 1 / page |
| `tiktok_get_transcript` | Transcript from the video's captions: full text, timed segments and available languages. A video without captions answers `available: false` and still costs 1 credit. | 1 |
| `tiktok_get_music` | One sound by id or URL: title, artist, duration, cover and how many posts use it. | 1 |
| `tiktok_get_music_posts` | Posts that use a sound, up to 30 per page. | 1 / page |
| `tiktok_get_hashtag` | One hashtag: id, post count and view count. | 1 |
| `tiktok_get_hashtag_posts` | Posts under a hashtag, up to 30 per page. | 1 / page |
| `tiktok_search` | Search by keyword: top, users, videos, photo posts, live or sounds, with an optional country. | 1 / page |

### YouTube (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `youtube_get_channel` | A channel by @handle, UC… id or URL: title, handle, description, subscriber, view and video counts, avatar and banner. | 1 |
| `youtube_get_channel_videos` | A channel's latest videos (about 30) or Shorts (up to about 48), newest first, one page. | 1 |
| `youtube_get_playlist` | Videos in a playlist, up to 50, one page. | 1 |
| `youtube_get_video` | One video or Short by id or URL: title, description, date, duration, tags and counts. | 1 |
| `youtube_get_comments` | Comments on a video, top or newest first, about 20 per page. | 1 / page |
| `youtube_get_comment_replies` | Replies to a comment, oldest first. | 1 / page |
| `youtube_get_transcript` | Transcript from the video's captions, with timed segments. | 1 |
| `youtube_search` | Search for videos, channels or playlists, 20 per page. | 1 / page |

### Reddit (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `reddit_get_subreddit` | A subreddit: name, id, description, weekly visitors and weekly contributions. | 1 |
| `reddit_get_subreddit_posts` | Posts in a subreddit, hot, new, top (by hour, day, week, month, year or all) or rising, up to 100 in one call. | 1 |
| `reddit_get_post_comments` | Comments on a post, replies included, up to 100 in one call. | 1 |
| `reddit_get_user` | A Reddit account: post and comment karma, cake day and avatar. | 1 |
| `reddit_search` | Search posts by keyword, up to 100 results in one call. | 1 |

### X (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `x_get_user` | A public X (Twitter) profile: name, bio, verification and exact follower, following and post counts. | 1 |
| `x_get_user_posts` | An account's latest posts and reposts, with likes, views, media and links. | 1 / page |
| `x_get_post` | One post by id or link: full text, author, counts, media, and the post it quotes or reposts. | 1 |

### Telegram, Bluesky and Pinterest (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `telegram_get_channel_posts` | Posts of a public Telegram channel, newest first, about 20 per page: text, date and views. | 1 / page |
| `bluesky_get_user` | A Bluesky profile by handle, did:plc id or link: name, bio, avatar and follower, following and post counts. | 1 |
| `bluesky_get_user_posts` | An account's posts and reposts, newest first, up to 100 per page. | 1 / page |
| `bluesky_get_user_followers` | An account's followers, up to 100 per page. | 1 / page |
| `pinterest_get_user` | A Pinterest profile: name, bio, website and follower, board and pin counts. | 1 |
| `pinterest_search` | Search pins by keyword, about 20 per page, with full-size images. | 1 / page |

### Threads (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `threads_get_user` | A public Threads profile by username or link: name, bio, bio links, avatar, verification, private flag and exact follower count. | 1 |
| `threads_get_user_posts` | An account's latest few posts (usually 4 to 6, one page, no older pages), newest first: text, date, likes, replies, reposts, quotes, shares and media. | 1 |
| `threads_get_post` | One post by its full threads.com link: text, date, counts, views and media, plus the author's follow-up posts and the top replies Threads shows first (up to about 30). | 1 |
| `threads_search` | Search posts by keyword, about 10, one page, in Threads' own order. | 1 |
| `threads_search_users` | Find accounts by username or display name, up to 10, one page. | 1 |

### Twitch, Snapchat, Facebook, SoundCloud and Linktree (beta)

| Tool | What it returns | Credits |
|---|---|---|
| `twitch_get_channel` | A Twitch channel by name or link: bio, exact follower count, partner status, whether it is live now, its last stream, social links, latest past broadcasts and clips, top clips and similar channels. | 1 |
| `twitch_get_channel_videos` | A channel's videos, 20 per page, newest or most viewed first, optionally only past broadcasts, highlights or uploads: title, date, duration, views and game. | 1 / page |
| `snapchat_get_user` | A public Snapchat profile by username or link: name, bio, website, category, subscriber count, related accounts, and when Snapchat shows them, highlights and Spotlight videos. | 1 |
| `snapchat_get_spotlight` | One Spotlight video by id or link: creator, caption, date, video and poster image, and views, likes, comments and shares. | 1 |
| `facebook_get_profile` | A public Facebook Page or profile by name or link: category, verification, bio, intro lines, website, email, phone, address, followers (as Facebook rounds them) and rating. | 1 |
| `facebook_search_pages` | Pages matching a name, up to 15, one page: category, verification, exact like count and the linked Instagram account with its follower count. | 1 |
| `soundcloud_get_user` | A public SoundCloud profile by username or link: name, bio, city, country, verification and exact follower / following / track / playlist / like counts. | 1 |
| `linktree_get_user` | A public Linktree page by username or link: name, bio, avatar, every link in page order (title, URL, type) and the social links. | 1 |

Platform pages in the REST docs: [YouTube](https://api.handlehaul.com/docs/youtube-api), [Reddit](https://api.handlehaul.com/docs/reddit-api), [X](https://api.handlehaul.com/docs/x-api), [Telegram](https://api.handlehaul.com/docs/telegram-api), [Bluesky](https://api.handlehaul.com/docs/bluesky-api), [Pinterest](https://api.handlehaul.com/docs/pinterest-api), [Threads](https://api.handlehaul.com/docs/threads-api), [Twitch](https://api.handlehaul.com/docs/twitch-api), [Snapchat](https://api.handlehaul.com/docs/snapchat-api), [Facebook](https://api.handlehaul.com/docs/facebook-api), [SoundCloud](https://api.handlehaul.com/docs/soundcloud-api), [Linktree](https://api.handlehaul.com/docs/linktree-api).

### Utilities

| Tool | What it returns | Credits |
|---|---|---|
| `resolve_instagram_url` | Any instagram.com link (profile, post, reel, story, highlight, hashtag, place, audio) turned into its type, ids and the tool to call next. | 0 |
| `get_balance` | Your plan, credit balance, rate limits and this key's usage this month. | 0 |

Prompts: `recent_follows` (who did an account recently follow) and `new_followers` (newest followers of an account). In Claude Code they appear as `/mcp__handlehaul__recent_follows` and `/mcp__handlehaul__new_followers`.

The live tool list is always at <https://api.handlehaul.com/mcp/server-card> and in the server's own `tools/list`.

## Limits and spending

Tool calls share your account's [rate limits](https://api.handlehaul.com/docs/rate-limits), credit balance and per-key caps with your REST calls. To cap what an assistant can spend, create a separate key for it in the dashboard with a monthly credit cap; calls past the cap answer `key_quota_exceeded` and are not charged.

## Links

- Website: <https://handlehaul.com>
- MCP setup guide: <https://api.handlehaul.com/docs/mcp>
- REST API docs: <https://api.handlehaul.com/docs>
- OpenAPI 3.1: <https://api.handlehaul.com/openapi.json>
- Server card: <https://api.handlehaul.com/mcp/server-card>
- AI catalog: <https://api.handlehaul.com/.well-known/ai-catalog.json>
- Official MCP Registry name: `com.handlehaul/social-data`
- Claude Agent Skill: <https://github.com/handlehaul/handlehaul-skill>
- JavaScript / TypeScript SDK: <https://github.com/handlehaul/handlehaul-js>
- Python SDK: <https://github.com/handlehaul/handlehaul-python>
- Status: <https://api.handlehaul.com/status>
- Support: support@handlehaul.com

## License

MIT for the contents of this repository (docs and metadata). Use of the hosted API is subject to the [HandleHaul API terms](https://api.handlehaul.com/terms) and [acceptable use policy](https://api.handlehaul.com/docs/acceptable-use).

HandleHaul is operated by Oxynlabs, LLC and is not affiliated with Instagram, Meta, TikTok, YouTube, Google, Reddit, X, Telegram, Bluesky, Pinterest, Threads, Twitch, Snapchat, Facebook, SoundCloud or Linktree.
