# Privacy Policy — Filmweb Export

_Last updated: 2026-05-06_

## Plain-language summary

Filmweb Export is a **local-only** browser extension. It reads your
ratings from your Filmweb account using your existing browser session
and helps you push them to other movie-tracking sites you choose
(Letterboxd, Trakt, IMDb).

We — the extension authors — never see your data. Your ratings,
your Filmweb session, your API keys, and your OAuth tokens stay on
your computer, in your browser. Nothing is sent to any server we
operate, because there is no server we operate.

The only outbound traffic from this extension is the API calls you
explicitly trigger by clicking buttons in the popup — direct calls
from your browser to the sites you've chosen to migrate to or from.

## What data the extension accesses

- **Your Filmweb session cookie**, via the `cookies` browser
  permission scoped to `*.filmweb.pl`. Used to authenticate the
  Filmweb API calls that read your ratings. Never sent to anywhere
  other than `www.filmweb.pl`.
- **Your Filmweb rating data**, fetched from the Filmweb internal
  API endpoints (`/api/v1/logged/...`, `/api/v1/title/...`). This is
  data you can already see when you log into filmweb.pl in your
  browser.
- **Optional API keys you provide**: OMDb, TMDb, Trakt
  (Client ID + Secret). Only the values you paste into Settings.

## What the extension stores, and where

Everything is stored locally in your browser. Two storage areas are
used:

- **`chrome.storage.local`** — a per-extension key-value store that
  Chrome keeps on your computer. We use it for:
  - OMDb API key (if you set one)
  - TMDb API key (if you set one)
  - Trakt Client ID + Secret (if you set them)
  - Trakt OAuth tokens (after you click "Connect Trakt")
  - The matcher's "year drift" preference
- **IndexedDB** (database name `filmweb-to-imdb`) — three object
  stores:
  - `votes` — your rating rows + title metadata
  - `meta` — job status fields and your last-known username
  - `matcher_cache` — title→IMDb-ID lookups remembered across runs

These never leave your browser. The extension has no remote backend.
You can browse the contents at any time via DevTools → Application →
Storage.

## What data the extension sends, and where

The extension makes API calls **only when you click a button** in
the popup that initiates a job (Export, Match, or Send to a target).
The destinations are:

- **`www.filmweb.pl`** — to read your ratings. Authenticated with
  your existing Filmweb cookie.
- **`www.omdbapi.com`** — *only if you've provided an OMDb key*, and
  only during a Match job, to resolve title→IMDb-ID.
- **`api.themoviedb.org`** — *only if you've provided a TMDb key*,
  and only during a Match job, same purpose.
- **`api.trakt.tv`** — *only if you've configured Trakt*, used both
  for the matcher (their `/search` endpoints) and for pushing your
  ratings to your Trakt account (`/sync/ratings`).
- **(Phase 5, not yet built) `www.imdb.com`** — when the IMDb target
  ships, the extension will inject a content script into IMDb title
  pages to drive the rating widget. Same browser session you'd use
  manually; nothing leaves your browser.

The extension does **not** call any third-party analytics service,
tracking pixel, error-reporting service, or "phone-home" endpoint.
There are none.

## What the extension does *not* do

- It does not read or transmit cookies for any site other than
  `*.filmweb.pl`.
- It does not access browsing history, tabs you haven't pointed it
  at, or content from other sites.
- It does not collect any analytics or telemetry.
- It does not include any third-party tracking SDKs.
- It does not share your data with the extension authors or anyone
  else. We have no way to receive your data even if we wanted to.

## How to revoke and delete

- **Revoke Trakt access**: visit
  <https://trakt.tv/settings/applications>, find your registered
  app, and click "Revoke."
- **Wipe local data**: in the popup, click "Re-export from scratch"
  on the complete screen — this clears the IndexedDB stores. To
  also wipe Settings (API keys, Trakt tokens), uninstall the
  extension at `chrome://extensions` → Remove. Chrome deletes both
  IndexedDB and `chrome.storage.local` when an extension is removed.
- **Filmweb session**: log out of Filmweb in your browser. The
  extension immediately loses access; the session cookie is gone.

## Changes to this policy

If the extension ever changes what it accesses, stores, or
transmits, this document will be updated and the manifest version
will be bumped. Material changes will also be called out in the
extension's release notes on GitHub.

## Contact

Issues, questions, or concerns — file an issue at the project's
GitHub repository.
