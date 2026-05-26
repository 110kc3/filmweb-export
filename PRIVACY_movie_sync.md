# Privacy Policy — Movie Ratings Sync

*Last updated: 2026-05-26*

## Plain-language summary

Movie Ratings Sync is a **local-only** browser extension. It reads
your movie and series ratings from one rating site you choose
(Filmweb, IMDb, Letterboxd, or Trakt), keeps a local copy in your
browser, and helps you push those ratings to another rating site you
also choose (Letterboxd, Trakt, or IMDb — Filmweb as a destination is
not yet supported).

We — the extension authors — never see your data. Your ratings, your
session cookies, your API keys, and your OAuth tokens all stay on
your computer, in your browser. Nothing is sent to any server we
operate, because there is no server we operate.

The only outbound traffic from this extension is the API calls and
page navigations you explicitly trigger by clicking buttons in the
popup (Export, Match, Send to target, or — if you opt in — a
scheduled automatic sync). Those calls go directly from your browser
to the rating sites you've chosen.

## What data the extension accesses

- **Your session cookies for the source / destination sites you
  use**, via the `cookies` browser permission. Scoped to:
  - `*.filmweb.pl` — when Filmweb is your source.
  - `*.imdb.com` — when IMDb is your source or destination.
  - `*.trakt.tv` — only the cookies used by Trakt's OAuth handshake;
    the actual rating reads / writes go through the Trakt API, not
    cookies.
  These are used to authenticate the requests that read your ratings
  or submit new ones. Cookies are never sent anywhere other than the
  site they belong to.
- **Your rating data** from whichever source you picked:
  - From **Filmweb** — via Filmweb's internal API
    (`/api/v1/logged/...`, `/api/v1/title/...`).
  - From **IMDb** — by opening your ratings page
    (`https://www.imdb.com/user/<ur-id>/ratings/`) in a background tab
    and reading the rendered DOM.
  - From **Letterboxd** — by parsing a `ratings.csv` (or full
    `.zip` data export) that you upload to the popup. The extension
    does not log into Letterboxd; the file you upload is the only
    data it sees.
  - From **Trakt** — via Trakt's official `/sync/ratings` API, using
    OAuth tokens you obtained by clicking "Connect Trakt."
  In every case, this is data you can already see yourself when you
  log into the site in your browser.
- **Optional API keys you provide**: OMDb API key, TMDb API key,
  Trakt Client ID + Secret. Only the values you paste into the
  popup's Settings panel. These are never required — the extension
  works without any of them in many source / destination
  combinations, and Trakt's `/search` endpoint covers most
  IMDb-ID resolution work for free once you've added a Trakt
  Client ID.

## What the extension stores, and where

Everything is stored locally in your browser. Two storage areas are
used:

- **`chrome.storage.local`** — a per-extension key-value store that
  Chrome keeps on your computer. We use it for:
  * OMDb API key (if you set one)
  * TMDb API key (if you set one)
  * Trakt Client ID + Secret (if you set them)
  * Trakt OAuth access + refresh tokens (after you click "Connect")
  * The matcher's "year drift" preference
  * IMDb push concurrency preference
  * UI language preference
  * Your saved From → To picker selection
  * Automatic-sync configuration (enabled / cadence) and last-run
    status, if you've turned auto-sync on
  * A parsed copy of any Letterboxd data export you've uploaded
    (kept so you don't have to re-upload between runs)
- **IndexedDB** (database name `movie-ratings-sync`) — two object
  stores:
  * `records` — your rating rows keyed by `${source}:${sourceId}`,
    plus title metadata and any matched IMDb IDs.
  * `submitted` — a per-destination ledger of which records have
    already been pushed to which target, so re-runs don't double-
    submit. Keyed by destination + record key.

These never leave your browser. The extension has no remote backend.
You can browse the contents at any time via DevTools → Application →
Storage.

## What data the extension sends, and where

The extension makes API calls and / or opens background tabs **only
when you click a button** in the popup that initiates a job (Export,
Match, Send to target, Connect Trakt, Disconnect Trakt) — or when an
automatic-sync alarm fires, if you've enabled it. The destinations
are:

- **`www.filmweb.pl`** — when Filmweb is your source, to read your
  ratings. Authenticated with your existing Filmweb cookie. Filmweb
  is **not** used as a destination yet, so no writes go to filmweb.pl.
- **`www.imdb.com`** — when IMDb is your source, to load your
  ratings page; when IMDb is your destination, to open each title
  page in a background tab and use the rating widget through your
  existing imdb.com session. No IMDb API key is required.
- **`api.trakt.tv`** — when Trakt is your source or destination, or
  when you've configured a Trakt Client ID and the matcher uses
  Trakt's free `/search` endpoint to resolve IMDb IDs. Reads use
  `/sync/ratings`; writes use `/sync/ratings` (POST) and the OAuth
  refresh flow uses `/oauth/token`.
- **`www.omdbapi.com`** — *only if you've provided an OMDb key*, and
  only during a Match job, to resolve a title + year to an IMDb ID.
  This host is in `optional_host_permissions` — Chrome only asks you
  to grant access to it the moment you paste a key into Settings and
  click Save.
- **`api.themoviedb.org`** — *only if you've provided a TMDb key*,
  and only during a Match job, same purpose as OMDb. Also gated
  behind `optional_host_permissions`.

The Letterboxd destination produces a local CSV download (handled by
the browser's normal Save-As dialog); the extension does not upload
anything to letterboxd.com. The Letterboxd source reads a file you
upload to the popup; again, no traffic to letterboxd.com.

The extension does **not** call any third-party analytics service,
tracking pixel, error-reporting service, or "phone-home" endpoint.
There are none.

## Automatic sync

If you opt in to automatic sync (Settings → Automatic sync → Enable
automatic sync), the browser will run the chosen From → To direction
on a schedule you pick (hourly / daily / weekly) using
`chrome.alarms`. Each scheduled run does the same work a manual click
would do — same hosts, same data flow — without opening the popup.
Auto-sync is silently skipped when the source needs a file upload
(Letterboxd) or the destination needs a file download — those still
require a click. The alarm is removed the moment you turn auto-sync
off.

## What the extension does *not* do

- It does not read or transmit cookies for any site other than the
  three host-permission domains listed above.
- It does not access browsing history, tabs you haven't pointed it
  at, or content from other sites.
- It does not collect any analytics or telemetry.
- It does not include any third-party tracking SDKs.
- It does not share your data with the extension authors or anyone
  else. We have no way to receive your data even if we wanted to.
- It does not transmit your ratings to Filmweb (Filmweb-as-destination
  is not yet supported), Letterboxd (the push is a local CSV
  download), or anywhere besides the rating sites you've explicitly
  picked as your destination.

## Same-service "migration mode"

If you pick the same service on both sides (IMDb → IMDb,
Letterboxd → Letterboxd, or Trakt → Trakt) the extension acts as a
two-step bridge between two accounts on that same service: read
from account A, write to account B. You're responsible for signing
in to the right account between the two phases (an amber heads-up
banner in the popup reminds you). The data flow and the hosts
contacted are exactly the same as in any other From → To pair — no
extra data is collected for migration mode.

## How to revoke and delete

- **Revoke Trakt access**: open the popup → Settings → Trakt
  destination (OAuth) → Disconnect. This clears the saved OAuth
  tokens locally. You can also revoke server-side at
  <https://trakt.tv/settings/applications>, find your registered
  app, and click "Revoke."
- **Disable automatic sync**: Settings → Automatic sync → uncheck
  Enable automatic sync, then Save. The `chrome.alarms` entry is
  removed.
- **Wipe local data**: in the popup, click "Re-export from scratch"
  on the complete screen — this clears the IndexedDB stores. To
  also wipe Settings (API keys, Trakt tokens, Letterboxd buffer,
  picker selection, auto-sync config), uninstall the extension at
  `chrome://extensions` → Remove. Chrome deletes both IndexedDB and
  `chrome.storage.local` when an extension is removed.
- **Source session**: log out of Filmweb / IMDb / Trakt in your
  browser. The extension immediately loses access; the session
  cookie or OAuth token is gone.

## Outbound links in the popup

The popup includes a handful of plain hyperlinks — for example a
link to Trakt's OAuth application registration page, a "Support"
link in the footer (which points at the author's
`buycoffee.to/kc-it` page), and links to the rating sites' own
sign-in / data-export pages. Clicking these opens the destination in
a new browser tab using your normal browser session; the extension
does not pass any data or identifying parameters through them.

## Changes to this policy

If the extension ever changes what it accesses, stores, or
transmits, this document will be updated and the manifest version
will be bumped. Material changes will also be called out in the
extension's release notes (`CHANGELOG.md`).

## Contact

Issues, questions, or concerns — file an issue at the project's
GitHub repository.
