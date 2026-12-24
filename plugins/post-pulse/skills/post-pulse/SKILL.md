---
name: post-pulse
description: For people who post on daily.dev. Shows how your recent posts did, what commenters agree on, push back on and ask, and which comments still wait for your reply, with links. Read-only. Use when the user asks how their daily.dev posts are doing, what people said in the comments, what to reply to, or runs /post-pulse.
---

# Post Pulse

The user posts on daily.dev and wants to know how those posts landed. Give them three things: a **scoreboard** of their recent posts, a **comment digest** for the posts people talked about, and a **reply list** of comments that still wait for them. Then add **one lesson** for their next post, taken from the numbers.

## Requirements

One of:

- The daily.dev MCP server (`https://api.daily.dev/mcp`) connected to your agent, or
- A daily.dev personal access token in `DAILY_DEV_TOKEN` (https://daily.dev/settings/api, free accounts included). Base URL `https://api.daily.dev/public/v1`, header `Authorization: Bearer $DAILY_DEV_TOKEN`. Never send the token anywhere except `api.daily.dev`, and never print it.

Each step lists the MCP tool first and the REST call after it. If neither is available, tell the user in one line how to get a token and stop.

## Budget

Free accounts get about 200 API requests a month. A normal run uses **8 requests at most**: 1 for the profile, 1 for the totals, 1 for the post list and up to 5 for comment threads. Never go over 10 in one run. If the user asks about a single post, use only the requests that post needs.

## Steps

### 1. Who is asking

`getProfile` (`GET /profile/`). This response is **not** wrapped in `data`: read `id` and `username` from the top level. Keep `id`, because step 5 uses it to spot the user's own replies.

### 2. Totals for the period

`getProfileAnalytics` with `period` `30d` (`GET /profile/analytics/?period=30d`). Use `90d` if the user asks for a longer view or posts rarely.

- Each metric has `value` and `previous` (the equal window before). `null` means "can't be computed", which is never the same as 0. Don't show a trend when `previous` is `null`.
- `semantics: LIFETIME` means a running total, not a number for the period. Label it as such.
- `data.coverage.isComplete` false means history doesn't reach back the whole period. Say so in one line.

### 3. The post list

`getProfileAnalyticsPosts` with `period` matching step 2, `sort` `comments`, `limit` 50 (`GET /profile/analytics/posts?period=30d&sort=comments&limit=50`). Active posters easily have more than 20 posts a month, so always ask for 50. Don't page further.

Each item has `post` (`id`, `title`, `type`, `createdAt`, `commentsPermalink`, `source`) and the numbers for the period: `impressions`, `upvotes`, `comments`, and lifetime `outboundVisits`.

- **The numbers cover the period, not the post's life.** A post that went up before the period shows only what it earned inside it, so it can list 0 comments while its thread has older ones. Never call such a post "ignored".
- `impressions` is `null` for posts that daily history doesn't cover, usually ones from today or yesterday. Leave those out of ratios and call them "too new to count".
- For posts with impressions, work out **upvotes per 1,000 impressions**. That shows which posts people liked, not just which ones the feed showed most.
- **Rank the scoreboard yourself:** by comments, then upvotes, then impressions. The API sorts on one column only.

**Labelling posts.** Many posts have an empty `title`, typically shares where the user added no comment of their own. The API doesn't return the title of the shared article. Label those posts like this, and always add the `commentsPermalink` so the user can recognise them:

- `Share, <day> <month>`, for example "Share, 9 Nov".
- If `post.source.id` is not the user's `id`, the post went to a squad: add "in <source.name>".
- If you read the thread in step 5, add what the comments are about, marked as inferred: "(comments are about TypeScript 7.1)".

Never invent a title.

### 4. Pick the threads to read

Pick **up to 5 posts with `comments` > 0**, most comments first. If two posts are tied, take the newer one. Skip posts with no comments: there is nothing to digest.

### 5. Read each thread

`getPostsByIdComments` with `limit` 50 and `sort` `oldest` (`GET /posts/{id}/comments?limit=50&sort=oldest`). Each comment has `content`, `author` (`id`, `username`), `numUpvotes`, `permalink`, `createdAt` and nested `children` (replies). Read the children too. Don't page past the first 50: a thread longer than that gets a note saying so.

**Sort the signal from the noise first.** Many comments are reactions, not opinions. Count these as **reactions** and don't digest them:

- a GIF or image with no text, or only emoji
- one-word or stock replies: "Bookmarked", "nice", "great post", "thanks"
- self-promotion with no link to the post's topic

Everything else is **signal**. For each thread, sort the signal into:

- **Agree / add to it:** people who confirm or build on the post.
- **Push back:** disagreement or a correction. Note whether the correction looks right.
- **Questions:** anything asked of the author or the thread.

**Find what waits for a reply.** A top-level signal comment waits for the user when it is a question or pushback, and none of its `children` has `author.id` equal to the user's `id` from step 1. Comments by the user themself are never in this list.

**Find what's worth a reply.** Other signal comments the user hasn't replied to, such as someone sharing their own experience with the topic, aren't urgent, but a reply builds the conversation. Keep the 3 with the most `numUpvotes` for a separate, shorter list.

## Output

Keep it under 400 words and use this order:

```
📊 Post Pulse: last <30|90> days
Impressions <n> (<trend> vs previous <30|90> days) · Upvotes <n> · Comments <n>

Scoreboard
1. <title, or "Share, <date> · <source>"> · <impressions> impressions · ▲<upvotes> · 💬<comments> · <upvotes per 1k>
   <commentsPermalink>
2. ...

What people said
<post label> (<n> comments: <n> signal, <n> reactions)
  Agree: <one line>
  Pushback: <one line, with @username>
  Questions: <one line>

Reply to these
  • @username asked: "<short quote, under 15 words>"
    <comment permalink>

Worth a reply
  • @username: <what they said, in a few words>
    <comment permalink>

Next post
<one lesson, grounded in the numbers above>
```

- Show at most 5 rows in the scoreboard. Sum up the rest in one line, for example "+<n> more posts: <impressions> impressions, ▲<n>, no comments".
- **Explain big swings in the totals.** If the totals moved by more than half versus the previous period, check whether one post carries most of either period's impressions, and say so in one line. For example: "One share from 9 Nov brought 87% of this period's impressions."
- If a thread has only reactions, say so in one line, for example "<n> comments, all reactions". Don't make up a digest.
- If nothing waits for a reply, say "Nothing waits for you" instead of that list. Still show "Worth a reply" when it has entries. Skip it when it's empty.
- **Next post** is one lesson tied to something visible in the data, like "Your written posts got 3× the upvotes per 1k impressions of your shares" or "The posts with the most discussion all went up on a Monday". Use only fields you already fetched: don't make extra requests to find a lesson. If the data is too thin for a lesson (fewer than 3 posts with impressions), say so instead of guessing.

## Guardrails

- **Read-only.** This skill never posts, replies, upvotes or edits. The user replies themself, from the links.
- **Quote briefly and fairly.** Use short quotes from the thread itself, attributed by `@username`. Never put words in a commenter's mouth, and don't mock or judge anyone.
- **Numbers, not guesses.** Explain a result only with what the API shows: impressions, upvotes, comments, tags, type, date. Don't claim to know why the feed promoted or buried a post.
- **Stay in budget.** No more than 10 requests per run. If the user asks for more threads, tell them what it costs first.
