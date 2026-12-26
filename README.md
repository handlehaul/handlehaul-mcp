<a href="https://handlehaul.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/handlehaul/handlehaul-mcp/main/.github/assets/logo-on-dark.png"><img src="https://raw.githubusercontent.com/handlehaul/handlehaul-mcp/main/.github/assets/logo.png" alt="HandleHaul" width="233" height="48"></picture></a>

The [HandleHaul](https://handlehaul.com) MCP server: public social media data for AI assistants, from 14 platforms. It is hosted, so there is nothing to run. For Claude Code:

```bash
claude mcp add --transport http handlehaul https://api.handlehaul.com/mcp \
  --header "X-Api-Key: $HANDLEHAUL_API_KEY" --scope user
```

Ask "How many followers does @natgeo have on Instagram?" and the assistant calls `get_profile`. The answer, shortened (sample data, from a test key):

```json
{
  "data": { "id": "87873026", "username": "natgeo", "is_private": false, "counts": { "followers": 34026, "following": 426, "posts": 56 } },
  "meta": { "request_id": "req_...", "credits_charged": 0 }
}
```

There are 94 read-only tools for Instagram and TikTok, and in beta for YouTube, Reddit, X, Telegram, Bluesky, Pinterest, Threads, Twitch, Snapchat, Facebook, SoundCloud and Linktree. Beta platforms may get new fields.

## API key

Create a key at [api.handlehaul.com/signup](https://api.handlehaul.com/signup). Send it as `X-Api-Key: <key>` or `Authorization: Bearer <key>`.

The key spends your credits. Keep it in an environment variable or in the secret store of your client, never in a file you commit. In the examples below, `HANDLEHAUL_API_KEY` is your key.

## Setup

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

If your plan has request headers on custom connectors, you can skip the file: open Settings, Connectors, **Add custom connector**, and use the URL `https://api.handlehaul.com/mcp`, authentication **No sign-in** and the request header `x-api-key` with your key.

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
| Credential: Value | your key |
| Tools to Include | All, or pick the ones the workflow needs |

For fixed steps without AI, use an **HTTP Request** node with the [REST API](https://api.handlehaul.com/docs) and the same header.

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

Any other client: streamable HTTP, URL `https://api.handlehaul.com/mcp`, and one header, `X-Api-Key` or `Authorization: Bearer`. The server is stateless: each request is a JSON-RPC `POST`.

## Errors

A failed tool call returns a tool error with JSON the assistant can read. Failed calls are free.

```json
{
  "error": {
    "code": "private_account",
    "message": "This account is private. The API only covers public accounts.",
    "request_id": "req_...",
    "docs": "https://api.handlehaul.com/docs/errors"
  },
  "meta": { "request_id": "req_...", "credits_charged": 0 }
}
```

| Code | What the assistant should do |
|---|---|
| `private_account` | Say that the account is private |
| `user_not_found`, `post_not_found`, `item_not_found`, `transcript_not_found` | Check the spelling or the link once, then say that it is not there |
| `invalid_request`, `invalid_cursor` | Fix the arguments named in the message |
| `missing_api_key`, `invalid_api_key` | Ask you to check the key in the client's settings |
| `insufficient_credits`, `key_quota_exceeded` | Stop, and ask you to add credits or raise the cap of the key |
| `rate_limited`, `concurrency_limited`, `service_busy` | Wait `retry_after_seconds`, then try again |
| `upstream_unavailable`, `upstream_timeout` | Try again once or twice, then say that it did not work |

An error can also have `doc_url`, `retryable`, `param` and `allowed`. [All codes](https://api.handlehaul.com/docs/errors).

## Retries

The server does not repeat a call for you. `retry_after_seconds` in an error says how long to wait. Speed limits are per account, shared by all its keys and by your REST calls.

## Paging

Lists come in pages. The assistant sends `pagination.next_cursor` back as `cursor`. Each page is one billed call, so say how much you need: "the first page", "the last 50 posts".

- A list can end early. `meta.truncated` is `true` when the API knows that rows are missing.
- Follow lists do not promise an order. Compare rows by `id`. `meta.order` says how a page is sorted.

Each tool call is one API call, and `meta.credits_charged` has its cost. On Instagram and TikTok lists, a username we have to look up costs 1 extra credit, so numeric ids are cheaper. To limit what an assistant can spend, give it its own key with a monthly cap. [Prices](https://handlehaul.com/pricing).

## Tools

All tools are read-only and cover public accounts only. Your client gets the full list, with arguments, from the server.

### Instagram: accounts

| Tool | What it returns |
|---|---|
| `get_profile` | Profile by username or numeric id: id, name, bio, link, category, flags and counts. |
| `get_following` | Accounts it follows, up to about 200 a page. No order is promised. |
| `get_followers` | Accounts that follow it, up to 25 a page. No order is promised. |
| `search_users` | Accounts for a name or username, up to about 40. |
| `get_account_details` | Month and year it joined, country, and number of username changes. |
| `get_similar_accounts` | Similar accounts, up to about 80. `with_posts: true` gives up to 30, with their latest posts. |
| `search_following` | Finds a name in the accounts it follows ("does @a follow @b?"). |

### Instagram: posts, reels and comments

| Tool | What it returns |
|---|---|
| `get_posts` | Posts, newest first, about 12 a page, with counts. |
| `get_reels` | Reels, about 12 a page, by date (`sort: recent`) or views (`sort: views`). |
| `get_tagged_posts` | Posts the account is tagged in. |
| `get_reposts` | Posts the account reposted. |
| `get_longform_videos` | Long videos from the Features tab. Most accounts have none. |
| `get_post` | One post or reel by shortcode, id or link: caption, date, counts, media, owner, place and audio. |
| `get_post_stats` | Likes, comments and views for 1 to 20 posts in one call. |
| `get_post_insights` | Likes, comments, type, creation time, and if it ran as a boosted ad. |
| `get_comments` | Comments, about 15 a page: `top`, `newest` or `verified` first. |
| `get_comment_replies` | Replies to a comment. |
| `get_comment_likers` | Accounts that liked a comment. |
| `get_post_likers` | Accounts that liked a post, about 100 a page. |
| `get_all_post_likers` | Accounts that liked a post, in one call. Usually about 100 to 200 at most: check `meta.truncated`. |
| `search_posts` | Top posts and reels for a keyword, about 10 a page. |
| `get_post_embed` | Embed data for a post or reel link. Also opens instagram.com/s/ share links. |

### Instagram: stories, highlights and Add Yours

| Tool | What it returns |
|---|---|
| `get_stories` | Stories from the last 24 hours, with media links and expiry times. |
| `get_story` | One story by numeric id. |
| `get_highlights` | Story highlights: id, title, item count and cover. |
| `get_highlight_stories` | The stories inside one highlight. |
| `get_add_yours_template` | Who started an Add Yours sticker, its text and when. The id is `add_yours.template_id` on a story. |
| `get_add_yours_participants` | Accounts with a live story that uses the template. |
| `get_add_yours_stories` | Add Yours stories of up to 20 participants in one call. |

### Instagram: hashtags, places and audio

| Tool | What it returns |
|---|---|
| `search_hashtags` | Hashtags matching a word, with post counts. |
| `get_hashtag` | One hashtag and its post count. |
| `get_hashtag_posts` | Top posts for a hashtag. |
| `search_places` | Places by name, or near a point with `lat` and `lng`. |
| `get_place` | One place: name, category, address, coordinates, phone and website. |
| `get_place_posts` | Top or most recent posts tagged at a place. |
| `search_audio` | Songs and original audio used in Reels. |
| `get_trending_audio` | Audio that is trending on Reels. |
| `get_audio` | One song or original audio: title, artist, duration and number of reels. |
| `get_audio_reels` | Reels that use an audio. |

### TikTok

| Tool | What it returns |
|---|---|
| `tiktok_get_profile` | Profile by handle, numeric id or secUid: ids, bio, link, region, flags and counts. |
| `tiktok_get_posts` | Videos and photo posts, about 16 a page, newest first after any pinned posts. |
| `tiktok_get_reposts` | Videos it reposted, up to 30 a page. |
| `tiktok_get_liked` | Videos it liked, when that list is public. |
| `tiktok_get_followers` | Accounts that follow it, about 30 a page, with their counts. No order is promised. |
| `tiktok_get_following` | Accounts it follows, about 30 a page. No order is promised. |
| `tiktok_get_playlists` | Public playlists: id, name, video count and cover. |
| `tiktok_get_stories` | Stories that are live now. |
| `tiktok_get_suggested` | Accounts TikTok suggests next to this one, up to about 30. |
| `tiktok_get_post` | One video or photo post by id or link: caption, date, media, counts, author, sound and hashtags. |
| `tiktok_get_comments` | Comments, about 20 a page, with like and reply counts. |
| `tiktok_get_comment_replies` | Replies to a comment. |
| `tiktok_get_transcript` | Text and timed segments from the captions. Without captions: `available: false`, still 1 credit. |
| `tiktok_get_music` | One sound by id or link: title, artist, duration and number of posts. |
| `tiktok_get_music_posts` | Posts that use a sound, up to 30 a page. |
| `tiktok_get_hashtag` | One hashtag: id, posts and views. |
| `tiktok_get_hashtag_posts` | Posts under a hashtag, up to 30 a page. |
| `tiktok_search` | Top results, users, videos, photos, live or sounds for a keyword, by country. |

### YouTube (beta)

| Tool | What it returns |
|---|---|
| `youtube_get_channel` | Channel by @handle, id or link: title, description, counts, avatar and banner. |
| `youtube_get_channel_videos` | Latest videos (about 30) or Shorts (up to about 48), one page. |
| `youtube_get_playlist` | Videos in a playlist, up to 50, one page. |
| `youtube_get_video` | One video or Short by id or link: title, description, date, duration, tags and counts. |
| `youtube_get_comments` | Comments, about 20 a page: `top` or `newest` first. |
| `youtube_get_comment_replies` | Replies to a comment, oldest first. |
| `youtube_get_transcript` | Text and timed segments from the captions. |
| `youtube_search` | Videos, channels or playlists for a keyword, 20 a page. |

### Reddit (beta)

| Tool | What it returns |
|---|---|
| `reddit_get_subreddit` | One subreddit: name, id, description, weekly visitors and contributions. |
| `reddit_get_subreddit_posts` | Posts, up to 100 in one call: `hot`, `new`, `top` or `rising`. |
| `reddit_get_post_comments` | Comments on a post with their replies, up to 100 in one call. |
| `reddit_get_user` | One account: karma, cake day and avatar. |
| `reddit_search` | Posts for a keyword, up to 100 in one call. |

### X (beta)

| Tool | What it returns |
|---|---|
| `x_get_user` | Profile: name, bio, verification and counts. |
| `x_get_user_posts` | Latest posts and reposts, with counts, media and links. |
| `x_get_post` | One post by id or link, with the post it quotes or reposts. |

### Telegram, Bluesky and Pinterest (beta)

| Tool | What it returns |
|---|---|
| `telegram_get_channel_posts` | Posts of a public channel, newest first, about 20 a page: text, date and views. |
| `bluesky_get_user` | Profile by handle, did or link: name, bio, avatar and counts. |
| `bluesky_get_user_posts` | Posts and reposts, newest first, up to 100 a page. |
| `bluesky_get_user_followers` | Accounts that follow it, up to 100 a page. |
| `pinterest_get_user` | Profile: name, bio, website and counts. |
| `pinterest_search` | Pins for a keyword, about 20 a page, with images. |

### Threads (beta)

| Tool | What it returns |
|---|---|
| `threads_get_user` | Profile: name, bio, links, avatar, flags and follower count. |
| `threads_get_user_posts` | The latest few posts (usually 4 to 6), one page. |
| `threads_get_post` | One post by its full link, with the author's follow-ups and up to about 30 replies. |
| `threads_search` | Posts for a keyword, about 10, one page. |
| `threads_search_users` | Accounts for a name, up to 10, one page. |

### Twitch, Snapchat, Facebook, SoundCloud and Linktree (beta)

| Tool | What it returns |
|---|---|
| `twitch_get_channel` | Channel: bio, followers, live or not, last stream, recent videos, clips and similar channels. |
| `twitch_get_channel_videos` | Past broadcasts, highlights and uploads, 20 a page, by date or views. |
| `snapchat_get_user` | Public profile: name, bio, category, subscribers, related accounts, highlights and Spotlight videos. |
| `snapchat_get_spotlight` | One Spotlight video: creator, caption, date, video link and counts. |
| `facebook_get_profile` | Page or profile by name or link: category, bio, contact details, followers and rating. |
| `facebook_search_pages` | Pages for a name, up to 15, one page, with the linked Instagram account. |
| `soundcloud_get_user` | Profile: name, bio, city, country and counts. |
| `linktree_get_user` | Page: name, bio, avatar, every link in page order and the social links. |

### Account and links

| Tool | What it returns |
|---|---|
| `resolve_instagram_url` | What an instagram.com link points to: its type, ids and the tool to call next. Free. |
| `get_balance` | Your plan, credits, speed limits and the use of this key. Free. |

## Test keys

Keys that start with `hh_test_` return sample data and cost nothing. Use one to check your setup.

## Links

- [MCP guide](https://api.handlehaul.com/docs/mcp), [API docs](https://api.handlehaul.com/docs) and [OpenAPI document](https://api.handlehaul.com/openapi.json)
- [JavaScript SDK and CLI](https://github.com/handlehaul/handlehaul-js), [Python SDK](https://github.com/handlehaul/handlehaul-python) and [agent skill](https://github.com/handlehaul/handlehaul-skill)
- [Try the tools on Glama](https://glama.ai/mcp/connectors/com.handlehaul/social-data), and the [server card](https://api.handlehaul.com/mcp/server-card). Name in the MCP Registry: `com.handlehaul/social-data`
- [Changelog](CHANGELOG.md)
- Support: [support@handlehaul.com](mailto:support@handlehaul.com)

This repository holds the guide and the registry entry ([`server.json`](server.json)). The server itself is not in it.

HandleHaul is operated by Oxynlabs, LLC and is not affiliated with Instagram, Meta, TikTok, YouTube, Google, Reddit, X, Telegram, Bluesky, Pinterest, Threads, Twitch, Snapchat, Facebook, SoundCloud or Linktree.

MIT © Oxynlabs, LLC, for the files in this repository. The hosted server is covered by the [API terms](https://api.handlehaul.com/terms) and the [acceptable use policy](https://api.handlehaul.com/docs/acceptable-use).
