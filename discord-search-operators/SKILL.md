---
name: discord-search-operators
description: >-
  Constructs precise Discord search queries using filters and operators instead
  of dumping raw keywords into the search bar. Use this skill ANY time you need
  to find something in a Discord server — messages, files, links, announcements,
  discussions, shared resources, or pinned decisions. Trigger when the user says
  "find in discord", "search discord", "look up on discord", "check the server",
  or when you need to locate specific content in a Discord server or DM. Also
  use when operating Discord through MCP tools or browser automation. Discord
  search is limited compared to Google — no boolean OR/AND/NOT — so being
  strategic with the available filters matters even more. Read this before
  searching any Discord server.
---

# Discord Search Operators — Query Construction Skill

Discord's search is deceptively simple. It looks like a basic text search, but it has a set of filters that most people (and definitely most agents) never use. The catch: Discord does NOT support boolean operators (OR, AND, NOT) — so you can't do the fancy OR-group queries that work on Google. Instead, you need to be surgical with filter combinations.

For the full operator reference, see `references/operators.md`. This file focuses on the thinking process, gotchas, and patterns.

## Gotchas — Where You Keep Failing

### Gotcha 1: Searching the entire server when you should target channels
A 500-channel community server returns thousands of results for any common term. You search `setup guide` and get noise from #off-topic, #memes, and every channel where someone casually mentioned "setup". Use `in:#getting-started setup guide` or `in:#announcements setup guide`. The `in:` filter is your best friend — use it on EVERY search in a large server.

### Gotcha 2: Not filtering by content type
User asks "find me the config file someone shared". You search `config file`. No. Search `config has:file` — this filters to messages that actually have file attachments. Similarly, `has:link` for URLs, `has:image` for screenshots, `has:embed` for rich embeds (bot outputs, previews), `has:poll` for polls.

### Gotcha 3: Forgetting date filters on active servers
In a busy server, searching without date constraints returns results from 2 years ago buried under recent noise. Use `after:2026-03-01` to limit to recent messages, or `before:` and `after:` together for a date range. `during:2026-03-15` finds messages from a specific day.

### Gotcha 4: Not distinguishing humans from bots
In community servers, bots post a LOT — GitHub notifications, welcome messages, moderation logs, auto-replies. If the user wants human discussion, use the "More filters" author type to filter by User only (excluding bots and webhooks). On desktop, the More Filters panel lets you select author type: user, bot, or webhook.

### Gotcha 5: Ignoring pinned messages
Important decisions, rules, and resources are often pinned. If the user asks "what was the decision on X" or "what are the rules for Y", try `pinned:true X` before doing a broad search. Pinned messages are curated signal in a sea of noise.

### Gotcha 6: Not using exact phrases
Discord supports `"exact phrase"` matching with quotes, and `-term` exclusion. If you're searching for a specific error, config value, or exact name, always quote it: `"NEXT_PUBLIC_API_KEY"` not `NEXT_PUBLIC_API_KEY`. For exclusion: `deployment -test` to skip test deployment messages.

### Gotcha 7: Searching DMs when you should search the server (and vice versa)
Discord search is scoped to your current context — the server you're in, or DMs. If the user says "find that message Alex sent me", you need to be in the DM with Alex, not in a server. If they say "find what Alex posted in the dev channel", you need to be in the server. Get the scope right before searching.

### Gotcha 8: Running one vague search instead of multiple filtered passes
Discord doesn't support OR operators, so you CAN'T do `(setup|config|install) in:#help`. Instead, plan 2-3 targeted searches: first `setup in:#help`, then `config in:#help`, then `install in:#getting-started`. Multiple precise searches > one vague one.
## Instead of This, Do This

### Finding Shared Resources

**BAD:** `python tutorial`
**GOOD:** `python tutorial has:link in:#resources after:2025-01-01`
Why: target the resources channel, filter to messages with actual links, add date for freshness.

**BAD:** `config file`
**GOOD:** `config has:file in:#dev`
Why: `has:file` filters to messages with actual file attachments. narrows to the dev channel.

**BAD:** `screenshot of the bug`
**GOOD:** `bug has:image in:#bug-reports from:username`
Why: `has:image` + channel + user narrows from thousands of results to exactly what you need.

### Finding Decisions and Context

**BAD:** `meeting notes`
**GOOD:** `meeting notes pinned:true in:#team-updates`
Why: important decisions get pinned. check pins first, then broaden if needed.

**BAD:** `what did the team decide about the API`
**GOOD:** `API decision in:#engineering after:2026-01-01` then `API pinned:true in:#engineering`
Why: two-pass approach — first search recent discussion, then check pins for the formalised decision.

**BAD:** `announcement`
**GOOD:** `in:#announcements after:2026-03-01` (no keyword needed — the channel IS the filter)
Why: sometimes the best search is just narrowing to the right channel + date range with no keywords at all.

### Tracking Specific People or Bots

**BAD:** `deploy notification`
**GOOD:** `from:github-bot deploy in:#deployments has:embed`
Why: bot messages are embeds. filter by bot name + channel + content type.

**BAD:** `what did alex say about the migration`
**GOOD:** `from:alex migration in:#backend after:2026-02-01`
Why: `from:` + keyword + channel + date. four filters, surgical precision.

**BAD:** `moderator warning`
**GOOD:** `from:ModBot warning in:#mod-log` or use More Filters > Author type: Bot
Why: moderation actions come from bots. filter by author type.

### Date-Specific Searches

**BAD:** `last week's standup`
**GOOD:** `in:#standup after:2026-03-15 before:2026-03-22`
Why: "last week" is meaningless to Discord. use concrete date ranges with `after:` and `before:`.

**BAD:** `yesterday's discussion`
**GOOD:** `in:#general during:2026-03-21`
Why: `during:` targets a specific day. way more precise than scrolling.

### Large Community Server Searches

**BAD:** `help with nextjs`
**GOOD:** `nextjs has:link in:#help-forum after:2026-01-01` then `nextjs in:#resources has:link`
Why: in a 10k-member community server, raw keyword search is useless. narrow by channel, content type, and date. do multiple passes if needed.

**BAD:** `interesting discussion about AI`
**GOOD:** `AI in:#general after:2026-03-01` then `AI pinned:true` then `AI has:link in:#resources`
Why: "interesting" isn't searchable. check recent general discussion, then pins, then resource links. three passes, each adding signal.

**BAD:** `looking for a specific plugin someone recommended`
**GOOD:** `plugin has:link in:#recommendations` then `plugin has:link in:#general after:2026-01-01`
Why: recommendations with links are what you want. check the recommendations channel first, then broaden.

## The Search Process for Discord

Discord's limited operators mean your strategy matters more than your syntax. Think in these steps:

**1. Identify the scope** — which server? which channel(s)? DMs? Always start by narrowing with `in:`.

**2. Identify the content type** — is the user looking for a file (`has:file`), a link (`has:link`), an image (`has:image`), a bot message (`from:botname`), or text discussion? Add the appropriate `has:` filter.

**3. Identify the time window** — when was this likely posted? Use `after:`, `before:`, or `during:` to constrain the date range. In active servers this is crucial.

**4. Identify the author** — do we know who posted it? `from:username` is extremely powerful for narrowing results. On desktop, "More Filters" lets you filter by author type (user/bot/webhook).

**5. Add keywords last** — with good filters in place, even a single keyword is often enough. Don't lead with keywords alone.

**6. Plan multiple passes** — since Discord has no OR operator, you can't cover synonyms in one query. If the first search doesn't hit, try alternative terms in a second search with the same filters.

## Working with Discord via MCP or Browser Automation

When using Discord programmatically (MCP tools, Discord API, or browser automation):

**MCP tools:** If your MCP provides a search function, pass the full filter string as-is: `from:username has:link in:#channel after:2026-01-01 keyword`. The filters work the same way as the search bar.

**Browser automation:** Click the search bar (top right) or use Ctrl+F / Cmd+F. Type the full query with filters. Wait for results to load — Discord search can be slow on large servers. Use the sort dropdown (Newest/Oldest/Most Relevant) to control result order.

**API limitations:** The Discord API's message search endpoint (`GET /guilds/{id}/messages/search`) supports query parameters for `content`, `author_id`, `channel_id`, `has`, `min_id`/`max_id` (for date ranges via snowflake IDs), and more. Map the search bar filters to these API params when building programmatic searches.

**Rate limits:** Discord API search is rate-limited. Don't fire 10 searches in rapid succession — plan your queries, do 2-3 targeted ones with pauses between them.

## Quick Gut Check Before Searching

- Did I narrow with `in:#channel`? (in large servers, ALWAYS)
- Did I add `has:` for the right content type? (link, file, image, embed, poll)
- Did I add date filters? (`after:`, `before:`, `during:`)
- Did I specify `from:` if I know the author?
- Did I check `pinned:true` first for decisions/rules/important info?
- Am I planning 2-3 targeted searches instead of one vague one?
- Did I use `"exact quotes"` for specific phrases or error messages?
- Did I use `-exclusion` to remove irrelevant results?

For the full operator reference (syntax, values, limitations), see `references/operators.md`.
