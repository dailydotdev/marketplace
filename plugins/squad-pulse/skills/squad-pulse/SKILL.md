---
name: squad-pulse
description: Weekly briefing for daily.dev Squad admins and moderators. Lists the posts waiting for review with a recommendation on each, the questions on the Squad's posts that nobody has answered, and how impressions moved week over week. Use when the user asks how their Squad is doing, what needs moderating, or for a Squad briefing.
---

# Squad Pulse

Build one short briefing about a daily.dev Squad the user moderates. It answers three questions, in this order:

1. What is waiting on me? (pending posts)
2. Who is waiting on an answer? (unanswered questions in comments)
3. Is the Squad growing? (impressions, this week against last week)

The skill is read-only by default. Its only write action is moderating pending posts, and only the posts the user names in this conversation.

## Requirements

- The daily.dev MCP server at `https://api.daily.dev/mcp`, or a personal access token for the public API at `https://api.daily.dev/public/v1`, sent as `Authorization: Bearer <token>` to `api.daily.dev` only.
- The user must be an admin or moderator of the Squad. Regular members can't see pending posts or analytics.
- Moderating needs the `write` scope. The briefing itself needs read access only.

Tool names in this file are the MCP tool names, which match the API's operation IDs. With a token instead of MCP, call the matching endpoint from the OpenAPI spec at `https://api.daily.dev/public/v1/docs/json`.

## Request budget

Free accounts get 200 API requests per 30 days, shared across all tokens, apps and MCP calls. A run normally uses 6 to 10 requests.

- Ask before going above 10 requests in one run.
- Retry a failed call at most once.
- On a 429, read `retry-after`, tell the user how long to wait, and stop.

## Steps

### 1. Pick the Squad

Call `getSquads`. Keep only Squads where the user's role is admin or moderator.

- None: stop. Say that Squad Pulse needs an admin or moderator role, and name the Squads the user is a member of.
- One: use it.
- More than one: use the Squad the user named. If they named none, list the Squads and ask which one. Don't brief several Squads in one run.

### 2. Load the Squad

Call `getSquadsById`. Keep the name, handle, member count, whether post approval is on, and the rules.

### 3. Pending posts

If post approval is off, skip this step and write "Post approval is off, so nothing waits for review."

Otherwise call `getSquadsByIdPendingPosts`. For each pending post, note the title, author, time since submission, and link or a one-line summary of the text.

Give each post one recommendation with one reason:

- **Approve**: fits the Squad's topic and breaks no rule.
- **Reject**: breaks a specific rule, or duplicates a post the Squad shared in the last 7 days. Quote the rule number or name the duplicate.
- **Look yourself**: you can't judge from the title and summary, or the case is borderline.

Never recommend rejecting a post because of its opinion or tone. That is the moderator's call.

### 4. Unanswered questions

Call `getFeedsSourceSource` with the Squad's id or handle and `limit` set to 50 to get the Squad's latest posts. Keep the posts whose `createdAt` falls in the last 7 days, and choose up to 3 of them with the highest `numComments`. If none of them has comments, write "No comments on this week's posts." and go to step 5.

Call `getPostsByIdComments` for each chosen post. Flag a comment only when all of these are true:

- It asks something: a question, a request for a source, or a request for help.
- It is more than 12 hours old.
- Nobody has replied to it who is the post's author or a Squad admin or moderator. If the comments don't show roles, call `getSquadsByIdMembers` twice, once with `role=moderator` and once with `role=admin`, and match names against both lists. An unfiltered call returns only 20 members, so don't rely on it.

Skip praise, jokes and one-word comments. Flag at most 5 comments in total, oldest first. Quote at most 15 words of each.

### 5. Growth

Call `getSquadsByIdAnalyticsHistory`, which returns daily impressions for up to 45 days. Add up the last 7 full days and the 7 days before them. Report both totals and the change in percent, rounded to a whole number.

If there are fewer than 14 days of data, report what exists and say so.

Report facts, not causes. "Impressions rose 12% against the week before" is fine. "Engagement rose because of better titles" is a guess, so leave it out.

## Output

Use this structure, in plain text with full links. Stay under about 250 words unless the user asks for more. When a section is empty, keep its heading and write one line saying why.

```
Squad Pulse: <Squad name> (@<handle>), week of <date>

Waiting on you (<n> pending)
- "<title>" by @<author>, <age> ago
  <Approve | Reject | Look yourself>: <reason>
  <link>

Unanswered (<n>)
- @<commenter> on "<post title>", <age> ago: "<question, 15 words max>"
  <link>

Growth
- Impressions: <last 7 days> vs <7 days before> (<+/-x%>)

Requests used: <n>
```

## Moderating

If there are pending posts, ask once after the briefing: "Want me to approve or reject any of these? Name the posts."

- Act only on the posts the user names, with the action they name.
- "Do what you suggested" covers exactly the posts and recommendations in the briefing. Restate that list and wait for a yes before calling anything.
- Rejecting is destructive, so confirm every rejection by title first.
- Call `postSquadsByIdPendingPostsModerate` with the post `ids` and a `status` of `approved` or `rejected`. One call takes up to 50 ids, so send the approvals together, and split a batch only above 50.
- Every rejection needs a `rejectionReason` from this fixed list: `OFF_TOPIC`, `VIOLATION`, `PROMOTIONAL`, `DUPLICATE`, `LOW_QUALITY`, `NSFW`, `SPAM`, `MISINFORMATION`, `COPYRIGHT`, `OTHER`. Use `VIOLATION` for a broken Squad rule, `DUPLICATE` for a repeat post, or whichever fits the user's reason. Posts rejected for different reasons go in separate calls.
- Put the user's own words, if they gave any, in `message` (250 characters max). Never put them in `rejectionReason`.
- Report the result per post. If a call fails, name the posts in it and stop. Don't loop.

## Never

- Approve, reject, block, change roles, or edit the Squad without an explicit instruction in this conversation.
- Publish posts or comments. If the user wants help answering a flagged question, draft the reply and let them post it.
- State a number you did not get from the API. If a call fails, say which section is missing and why.
