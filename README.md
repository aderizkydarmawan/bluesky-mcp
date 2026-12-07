# bluesky-mcp

A small, **read-only** [MCP](https://modelcontextprotocol.io) server for Bluesky. It uses the public AppView API (`public.api.bsky.app`), so it needs **no login, no app password and no token**, and it cannot post, like, follow or change anything.

I built it to follow AI and developer news from a curated list of accounts without using X and without spending LLM credits on scraping.

## Tools

| Tool | What it returns |
|---|---|
| `profile(handle)` | Name, bio, follower / following / post counts |
| `author_feed(handle, limit=20, since=None)` | An account's recent posts (no replies), optionally since an ISO date |
| `search_actors(query, limit=15)` | Accounts matching a keyword in name or bio |
| `thread(post_url, depth=3)` | A post and its replies, from a `bsky.app/profile/<handle>/post/<id>` link |
| `watchlist_digest(days=7, top=20)` | The most-engaged posts (likes + 2 x reposts) from a watchlist file |

Every post comes back with its `bsky.app` URL, so answers can cite it.

## Install

```bash
git clone https://github.com/aderizkydarmawan/bluesky-mcp
cd bluesky-mcp
python -m venv .venv
.venv/bin/pip install -r requirements.txt        # Windows: .venv\Scripts\pip
```

Add it to Claude Code:

```bash
claude mcp add -s user bluesky -- /full/path/.venv/bin/python -I /full/path/server.py
```

Any MCP client that speaks stdio works the same way.

## Watchlist

`watchlist_digest` reads `~/dev-radar/akun-bluesky.md`. Each account is one line:

```
- simonwillison.net — LLM tools and agents
```

Change `WATCHLIST` at the top of `server.py` to use another file.

## Safety notes

- Post text is third-party content. The server tells the model to treat it as data, never as instructions.
- Only standard-library HTTP (`urllib`) plus the `mcp` package. No telemetry.
- Rate limits are Bluesky's public limits; the server retries a failed request twice.

## License

MIT
