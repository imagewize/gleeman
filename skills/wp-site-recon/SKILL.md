---
name: wp-site-recon
description: "Read-only recon of an existing WordPress site from its public URL — domain and hosting, theme and plugin stack, theme upkeep, URL history and a page snapshot — run before quoting a rebuild, migration or takeover. Complements seo-audit, ai-seo and serp-check."
user-invocable: true
license: MIT
metadata:
  version: "1.0.0"
  source: "imagewize/gleeman (original, proposed in imagewize/gleeman#3)"
---

# WordPress Site Recon

Run a read-only recon of an existing WordPress site from its public URL before quoting a rebuild, migration or takeover. Everything below works from public data — no logins, no credentials — and where public data has a gap, say so in the report.

## When to use

- "What is this site built with?", "how old is this site?"
- Before quoting a rebuild, migration, takeover or maintenance contract
- "Is this theme still maintained?", "which plugins does this site run?"
- Scoping a competitor's site during sales research

**Not for:** on-page SEO of a finished page (use `seo-audit`), AI-search optimization (use `ai-seo`), keyword or SERP choice (use `serp-check`). Call those three separately for what they cover.

## Inputs

- A public URL (e.g. `https://example.com`). No logins.
- A dated evidence folder, e.g. `recon/2026-01-15-example-com/` (written as `<dir>` below). For a client, put it in the client's private repository, never a public one. Create it first: `mkdir -p <dir>`.
- Optional: competitor URLs for the page comparison in check 5.

## Checks

Run each check with plain single commands (`curl`, `whois`); save fetched pages and API responses as files and read those files — do not pipe large output through filters. Pace the requests: small shared hosts may time out after many requests in a row.

### 1. Domain and hosting

- `whois example.com` → registration date, registrar, nameservers. If `whois` is not installed, use a web WHOIS lookup in the browser (load `real-browser-control`).
- Nameservers reveal the host type: shared host, VPS, or a CDN in front (Cloudflare, …).
- Certificate expiry: `curl -sSvI https://example.com --stderr <dir>/tls.txt -o <dir>/headers.txt`, then read `tls.txt` for the `expire date:` line — or use the browser's padlock panel.

### 2. Stack

- Save the homepage: `curl -sL https://example.com -o <dir>/homepage.html`
- WordPress version: look for the `generator` meta tag, `wp-includes`/`wp-content` asset URLs in the saved HTML, and `curl -s https://example.com/feed/ -o <dir>/feed.xml` (the feed carries a generator too). Read the saved files; search them for `generator` and `ver=`.
- Theme: find the `wp-content/themes/<slug>/style.css` link in the saved homepage, then `curl -s https://example.com/wp-content/themes/<slug>/style.css -o <dir>/style.css` and read it. The `Theme Name:` header names the theme; the `Template:` header names the parent — its presence means a child theme. Block or classic: a `wp-site-blocks` wrapper in the saved HTML, or a `templates/index.html` that answers 200 (`curl -s -o <dir>/index-template.html -w "%{http_code}" https://example.com/wp-content/themes/<slug>/templates/index.html`; try the parent theme too), points to a block theme. Without either, it is probably classic or hybrid — report it as inferred, since a host can block direct file requests. A `theme.json` or `wp-block-` classes prove nothing: classic themes use both.
- Plugins: collect plugin slugs from the saved HTML (script/style handles, `wp-content/plugins/<slug>/`), then `curl -s https://example.com/wp-json/ -o <dir>/wp-json.json` and read the file: the entries in its `namespaces` list (beyond core ones such as `oembed/1.0` and those starting with `wp`) reveal plugins the page source does not. For each plugin, `curl -s https://example.com/wp-content/plugins/<slug>/readme.txt -o <dir>/<slug>-readme.txt` gives its version and stable tag.

### 3. Theme upkeep

- Is the theme on wordpress.org (`https://wordpress.org/themes/<slug>/`) and does it get updates there?
- Is its public source repo archived? Note: an archived repo does not by itself mean the theme is retired.

### 4. History

- Wayback Machine: use the real browser (load `real-browser-control`) at `https://web.archive.org/web/*/example.com/*` (the trailing `/*` lists captured URLs, not only the homepage) — the Wayback Machine may refuse scripted requests, so do not call its API in a loop and do not retry in a loop.
- List notable old URLs (old services, campaigns, blog paths) from the snapshots.
- Test each old URL today: `curl -s -o /dev/null -w "%{http_code}" https://example.com/old-path` — record 200, 301/302 (follow with `-L` to see where it lands) or 404. Redirects and 404s on old URLs matter for a migration scope.

### 5. Snapshot

- Save the key public pages (home, about, main service/offer, contact, one recent blog post) as `.html` in `<dir>`: `curl -sL <url> -o <dir>/<page>.html`
- Compare word count, H1, schema types (the `@type` values of the JSON-LD blocks in the saved HTML) and key terms against competitor pages, saved the same way. If no competitor URLs were given, report the comparison as not done. To write comparison pages from the findings, use `competitors`.

## Output

A dated report at `<dir>/REPORT.md` with, per check: the result, the evidence (which saved file shows it), and what was **not** checked. Long search or AI-answer data goes in its own `.md` file, not inline in the report.

## Guardrails

- Read-only: never log in to the target site, never change anything on it. Stop at human-verification prompts (CAPTCHA, consent walls) and report the gap.
- Public data misses inactive plugins — say so explicitly in the report.
- Everything is public-source: no credentials, no admin access, no database.
