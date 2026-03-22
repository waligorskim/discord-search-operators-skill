# Discord Search Operators — Full Reference

## All Available Operators

| Operator | Syntax | What it does | Example |
|---|---|---|---|
| **From user** | `from:username` or `from:@user` | Messages sent by a specific user | `from:alex deployment` |
| **In channel** | `in:#channel` | Messages in a specific channel | `in:#announcements update` |
| **Mentions user** | `mentions:username` or `mentions:@user` | Messages that @mention a specific user | `mentions:@alex` |
| **Has content type** | `has:type` | Messages containing a specific content type | `has:link nextjs tutorial` |
| **Before date** | `before:YYYY-MM-DD` | Messages sent before a date | `before:2026-03-01` |
| **After date** | `after:YYYY-MM-DD` | Messages sent after a date | `after:2026-01-01` |
| **During date** | `during:YYYY-MM-DD` | Messages sent on a specific date | `during:2026-03-15` |
| **Pinned** | `pinned:true` or `pinned:false` | Filter pinned or unpinned messages | `pinned:true rules` |
| **Exact phrase** | `"phrase"` | Match exact phrase (with quotes) | `"connection refused"` |
| **Exclude term** | `-term` | Exclude messages containing this term | `deploy -test -staging` |

## `has:` Values

| Value | What it matches |
|---|---|
| `has:link` | Messages containing URLs/hyperlinks |
| `has:image` | Messages containing images (png, jpg, gif, etc.) |
| `has:video` | Messages containing video files or embeds |
| `has:file` | Messages containing file attachments (any type) |
| `has:embed` | Messages containing rich embeds (bot outputs, link previews, etc.) |
| `has:poll` | Messages containing Discord polls |
| `has:sticker` | Messages containing stickers |
| `has:sound` | Messages containing soundboard sounds |

## More Filters (Desktop/Browser Only)

The "More Filters" panel on desktop provides additional filtering:

| Filter | Options | Use case |
|---|---|---|
| **Author type** | User, Bot, Webhook | Filter out bot spam, or find only bot messages |
| **Date range** | Before/After/During pickers | Visual date selection instead of typing |
| **Combined filters** | All of the above together | Stack multiple criteria in one search |

## Sorting Options (Desktop/Browser Only)

After searching, click the sort icon to choose:

| Sort | What it does |
|---|---|
| **Newest** | Most recent messages first (default) |
| **Oldest** | Earliest messages first |
| **Most Relevant** | Best matches to your search terms |

## What Discord Search CANNOT Do

These are common expectations that Discord does NOT support:

| Feature | Status | Workaround |
|---|---|---|
| **Boolean OR** (`term1 OR term2`) | Not supported | Run separate searches for each term |
| **Boolean AND** (`term1 AND term2`) | Not supported (implicit AND by default) | Terms are already AND-ed — `deploy backend` finds messages with both |
| **Boolean NOT** (`NOT term`) | Not supported | Use `-term` exclusion instead |
| **Filetype filtering** (`filetype:pdf`) | Not supported | Use `has:file` + keyword for the filename |
| **Regex / wildcard** | Not supported | Use exact phrases or multiple searches |
| **Cross-server search** | Not supported | Search one server at a time |
| **Cross-DM search** | Limited (mobile only, desktop in experiment) | Search individual DMs |
| **Content of files** | Not supported | Discord only searches message text, not file contents |
| **Thread-specific search** | Not directly supported | Messages in threads ARE indexed — use keywords + `in:#parent-channel` |

## Date Format

Discord dates use **YYYY-MM-DD** format:
- `after:2026-03-01` — messages after March 1, 2026
- `before:2026-03-15` — messages before March 15, 2026
- `during:2026-03-10` — messages on March 10, 2026
- Combine for ranges: `after:2026-03-01 before:2026-03-07` — messages from March 1-6

## Search Scope Rules

- **In a server:** Search indexes all channels you have permission to see in that server
- **In DMs:** Search indexes the current DM conversation only
- **Keyboard shortcut:** `Ctrl+F` (Win) / `Cmd+F` (Mac) — opens search scoped to current channel
- **Global search:** Click the search bar (top right) — searches the entire current server
- **Index note:** Large servers may take time to index initially. First searches might be slow.
## Common Filter Combinations

```
# Find shared resources in a specific channel
has:link in:#resources keyword

# Find files someone shared recently
from:username has:file after:2026-03-01

# Find bot notifications about deployments
from:github-bot in:#deployments has:embed

# Find pinned decisions
pinned:true in:#engineering

# Find recent images in a channel
has:image in:#design-feedback after:2026-03-01

# Find a specific error message
"exact error text" in:#help-forum

# Find everything someone said on a specific day
from:username during:2026-03-15

# Exclude test/staging discussions
deployment -test -staging in:#backend after:2026-03-01

# Find announcements from last month
in:#announcements after:2026-02-01 before:2026-03-01

# Find poll results
has:poll in:#team-decisions
```

## API Search Parameters (for MCP/programmatic use)

The Discord API search endpoint (`GET /guilds/{guild_id}/messages/search`) accepts:

| Parameter | Maps to | Example |
|---|---|---|
| `content` | Search keywords | `content=deployment` |
| `author_id` | `from:` filter | `author_id=123456789` |
| `channel_id` | `in:` filter | `channel_id=987654321` |
| `mentions` | `mentions:` filter | `mentions=123456789` |
| `has` | `has:` filter | `has=link` (can repeat for multiple) |
| `min_id` / `max_id` | Date range (via snowflake IDs) | Convert dates to snowflake IDs |
| `pinned` | `pinned:` filter | `pinned=true` |
| `sort_by` | Sort order | `sort_by=timestamp` or `sort_by=relevance` |
| `sort_order` | Sort direction | `sort_order=desc` or `sort_order=asc` |
| `offset` | Pagination | `offset=25` (results per page: 25) |

Note: The search API is rate-limited. Space your requests appropriately.
