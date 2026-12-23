---
name: github-weekly-stack-digest
description: "Generates a weekly digest of the most relevant daily.dev posts based on your repository\u2019s actual tech stack and publishes it as a GitHub Discussion."
---

# Weekly Stack Digest

Generates a weekly digest of the most relevant daily.dev posts aligned with the repository’s actual tech stack and publishes (or updates) a GitHub Discussion.

## When to use
- User asks to “generate digest”, “weekly digest”, “update stack digest”, or “stack digest”.
- Scheduled run (GitHub Action, cron, or bot).

## Steps

1. Identify the repository (current context or provided `owner/repo`).

2. Read dependency manifests at the root (and workspaces if present):
   - `package.json` (+ lockfile)
   - `go.mod`
   - `Cargo.toml`
   - `requirements.txt` / `pyproject.toml`
   - `pom.xml` / `build.gradle` / `build.gradle.kts`

3. Extract the 5–10 most relevant tags/technologies.  
   Ignore highly specific development dependencies unless `.dailydev-digest.yml` says otherwise.

4. Search daily.dev for posts from the last week (or the period defined in config) matching those tags.  
   Sort by engagement (upvotes + comments). Limit to the configured maximum (default 10).

5. Group the posts into categories (only include a category if it has at least one post):
   - Breaking Changes & Migrations
   - Security
   - Performance
   - Developer Experience
   - Other highlights

6. Generate the markdown in the format below and publish or update the Discussion.

## Discussion format

```markdown
# Weekly Stack Digest – Week of {{DD/MM}}

Automatic digest based on this repository’s dependencies and the most relevant posts from [daily.dev](https://daily.dev).

## Breaking Changes & Migrations
- [Title](https://daily.dev/posts/...) — short summary · ↑ {{upvotes}} · 💬 {{comments}}

## Security
- ...

## Performance
- ...

## Developer Experience
- ...

---
*Generated automatically · Configure via `.dailydev-digest.yml` · Powered by daily.dev*
