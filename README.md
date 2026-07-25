# filmweb-export — privacy policies

This repository exists to **host privacy policies** for two browser extensions.
It contains no application code, and it is not where either extension is
developed.

| Policy | Extension |
|---|---|
| [PRIVACY.md](PRIVACY.md) | Filmweb Export — reads your Filmweb ratings and helps push them to Letterboxd, Trakt and IMDb |
| [PRIVACY_movie_sync.md](PRIVACY_movie_sync.md) | Movie Ratings Sync |

Extension stores require a stable, publicly reachable privacy-policy URL, and a
plain markdown file in a public repo satisfies that without standing up a site.
That is the entire purpose of this repo — which is worth stating, because
otherwise a repository holding two markdown files and nothing else looks
abandoned.

## Why it looks empty

- **No code**, by design. The Filmweb Export extension source lives in a
  separate repo (see `filmweb-to-imdb`).
- **No GitHub Pages.** The policies are read as rendered markdown on
  github.com; enabling Pages would create a second URL for the same text and a
  second thing to keep in sync.
- **No CI.** There is nothing to build or test.

## If you change a policy

Both files carry a `_Last updated:_` date at the top. Update it in the same
commit as the change — the date is what a store reviewer checks, and a stale one
is worse than no date. If a change alters what data leaves the user's machine,
it needs a matching update in the extension's store listing.

Both policies currently describe the same guarantee: the extensions are
local-only, there is no server operated by the author, and the only outbound
traffic is the API calls the user explicitly triggers.
