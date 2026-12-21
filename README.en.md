# HAR Analyzer

Load a HAR file and see which request is slow at a glance. Browser-only,
no sign-up, free — your data never leaves your device.

The difference: **masked by default, so you can hand it to someone else.** Secret headers (Authorization, Cookie, …) are hidden out of the box, so a bug-report screenshot never leaks a session token. No install, and the HAR file itself never leaves your device.

**▶ Try it: https://kurimob-cmd.github.io/HARAnalyzer/**

[日本語README](README.md)

## Usage

1. DevTools → Network tab → Export HAR
2. Drop the `.har` / `.json` file onto this page (paste works too)
3. Or try the built-in sample HAR (slow API + a 500 error included)

## Features

- Request list + waterfall (Blocked / DNS / Connect / TLS / Send / Wait / Receive)
- Summary: count, total wall-clock time, average, errors, transfer size, slowest
- Aggregations by status and domain; slowest / largest Top 5
- Search & filters (URL / method / status / domain), sorting
- Request detail (headers, query, body, response)
- curl command generation with copy
- Secret header masking (Authorization / Cookie / Set-Cookie / X-Api-Key), on by default
- CSV / JSON export of filtered results
- Japanese / English toggle

## Developer tools series

- [Log Detective](https://kurimob-cmd.github.io/LogDetective/) — merge multiple logs onto one timeline
- Interceptlet / CurlLet — bookmarklets

Single `index.html`, no build step. Publish as-is on GitHub Pages.
