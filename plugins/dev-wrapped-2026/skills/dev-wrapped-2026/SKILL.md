---
name: dev-wrapped-2026
description: Generate a private local daily.dev reading almanac for 2026.
---

# Dev Wrapped 2026

Generate a private, deterministic reading report using the CLI in the Dev Wrapped project. It uses only the official daily.dev Reading History API and performs no writes to the account.

1. Locate the user's installed or cloned Dev Wrapped project. Do not assume an npm package is published or execute downloaded code without user approval.
2. Ask which IANA timezone to use only if neither the user nor their system provides one. Default to 2026 unless another year is requested.
3. Ask the user to configure their own token locally as `DAILY_DEV_TOKEN` if it is not set; never ask them to paste a token into chat or add it to a command, source file, transcript, or report. Do not use somebody else's token.
4. From the project, run `node bin/dev-wrapped.mjs --year 2026`. Pass `--tz` if the user wants a specific timezone. To preview with no credentials, use `--demo`. To limit request cost, use `--max-pages N`.
5. Give the user the local HTML path and the scan outcome (boundary, exhausted, budget, quota, or rate-limit). A page budget or rate limit is a partial scan; a year-to-date report is not a full-year report. Do not equate recorded opens with completed reads.
6. The HTML is private. Only use `--share` when asked, and do not upload or post any artifact automatically. Do not add a raw history export or transmit raw history to an LLM.
