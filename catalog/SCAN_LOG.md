# Source-scan coverage log

Honest record of which aggregator pages were actually fetched when building the
`catalog/` files, so coverage gaps are visible rather than assumed.

## Scanned successfully
| Source | Via | Yield |
|---|---|---|
| FMHY `video.md` | GitHub raw | streaming/DDL/torrent/anime firehose (mostly SPA rot, filtered) |
| FMHY `reading.md` | GitHub raw | manga/comics/light-novel/ebook |
| FMHY `audio.md` | GitHub raw | music/audio |
| FMHY `torrenting.md` | GitHub raw | torrent indexers → idope, btdigg, bt4g, torrentquest, torr9, uztracker, rarbgdump |
| awesome-piracy (shakil-shahadat) `Readme.md` | GitHub raw | confirmed the torrent set; libgen/deemix/the-eye |
| everythingmoe.com | WebFetch | ranked anime/manga/torrent → mangago; **flagged AnimeTosho defunct** |
| ~10 user-named torrent sites | `curl` liveness/API probe | domain updates (bitsearch.eu, limetorrents.fun) + new entries |

## Scanned via user-pasted content (fetcher is hard-blocked on reddit)
The fetcher cannot reach reddit (www + old both refused), so these were provided
as pasted wiki JSON and scanned from that:
| Page | Yield |
|---|---|
| r/Piracy megathread **anime** | SubsPlease, Erai-raws, Beatrice-Raws, Drevos, Project AcgnX (torrents); NoobSubs, ChauThanh (DDL); SeaDex, trace.moe, Kitsu, Kurozora (metadata/quality APIs) |
| r/Piracy megathread **all-purpose** | Rustorka, TorrentDownload.info, **developify (resolved)** (torrents); Meawfy, Scnlog, SoftArchive (warez/scene); xREL (scene DB) |

## Could NOT scan (still open)
| Source | Reason |
|---|---|
| reddit megathreads **movies_and_tv** + **music** | Same reddit block — paste them and I'll fold them in. |
| mediasavvy.pages.dev | Landing page only — redirects to `mediasavvy.wiki/Wiki/`; real lists not fetched. |
| hdvinnie Private-Trackers spreadsheet | Excluded by policy (invite-only trackers, not public endpoints). |

## Verified / resolved
- **developify.ca** — earlier "purpose unclear (403)"; the all-purpose megathread identifies it as **"The Torrent Database"**. Promoted from `excluded` to a real torrent source.
- **AnimeTosho** (animetosho.org) — CONFLICT: the site showed a "ceased operations 2026-05-09" notice when probed, but the anime megathread (moderator-approved, ~Jul 2026) still lists it active. Left in `excluded` with the conflict noted — verify before wiring.

## Known remaining gaps (for a future pass)
- The 3 reddit megathreads (need a non-blocked route — e.g. a mirror or manual paste).
- mediasavvy.wiki deep pages.
- FMHY `downloading.md` (DDL) not yet mined beyond `video.md`'s section.

## Opal connector expansion — 2026-09-29

Implemented and probed through the matching Opal adapters:

- NekoBT: JSON search → magnets (50 sampled anime releases).
- Shana Project: episode search → torrent downloads (50 sampled releases).
- Public Domain Torrents: movie catalog → downloadable torrent metadata.
- Royal Road and NovelFire: search → chapter lists → extracted reading text.
- Weeb Central and ComicBookPlus: listing → chapter/viewer image-page URLs;
  the app served first-page image bytes for both.
- Audius: public tracks and stream URLs; two range probes returned audio bytes.
- Added official NASA, BBC Global News and NPR Up First RSS feed definitions.

ComicBookPlus serves Opal's application User-Agent but rejected the generic
Chrome User-Agent. Its search filters the fetched latest-upload pages. Opal's
current reader caps are 128 comic pages and 400 novel chapters. No torrent media
or full audio file was downloaded during these checks.
One repeated NovelFire chapter request failed transiently; reopening the same
chapter succeeded.

Erai-raws, AcgnX, BT4G and MangaNato probes failed from this network. AnimeParadise
rendered its landing page but its assets were blocked. GetComics and KHInsider
responded; their download chains remain candidates. WuxiaClick needs a valid
search adapter rather than promotion based on a generic listing response.

## Automated reachability scans

Written by `.github/workflows/catalog-reachability.yml`. A probe runs from a datacenter IP, so `blocked-from-ci` and `unknown` mean *we could not see the site*, not that it is gone. Everything above this line is hand-written and is never modified by the workflow.

<!-- BEGIN AUTOMATED-SCANS (managed by .github/workflows/catalog-reachability.yml) -->

### 2026-11-29 06:52 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 12, `confirmed`: 48, `error-500`: 3, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `animeonsen` | `api_backed` in `anime-sources.json` | `blocked-from-ci` | `confirmed` |
| `hdencode` | `release_group_ddl` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `mangafire` | `manga` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `comicbookplus` | `comics` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `rutracker` | `sources` in `torrent-sources.json` | `confirmed` | `unknown` |
| `btdigg` | `sources` in `torrent-sources.json` | `unknown` | `confirmed` |
| `torr9` | `sources` in `torrent-sources.json` | `confirmed` | `error-500` |

Notes:

- `animeonsen` (anime-sources.json): https://animeonsen.xyz redirects to https://www.animeonsen.xyz/ (catalog url left as-is; confirm before editing)
- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `anidl` (ddl-sources.json): https://new.anidl.org redirects to https://anidl.org/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org -> HTTP 301 after following redirects (loop or too many hops); recorded `unknown`, not a death certificate -- verify by hand
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-11-22 06:52 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 16, `confirmed`: 45, `error-500`: 2, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `animeonsen` | `api_backed` in `anime-sources.json` | `confirmed` | `blocked-from-ci` |
| `hdencode` | `release_group_ddl` in `ddl-sources.json` | `confirmed` | `blocked-from-ci` |
| `rapidmoviez` | `release_group_ddl` in `ddl-sources.json` | `confirmed` | `blocked-from-ci` |
| `mangafire` | `manga` in `reading-sources.json` | `confirmed` | `blocked-from-ci` |
| `comicbookplus` | `comics` in `reading-sources.json` | `confirmed` | `blocked-from-ci` |

Notes:

- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `anidl` (ddl-sources.json): https://new.anidl.org redirects to https://anidl.org/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-11-15 06:52 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 11, `confirmed`: 50, `error-500`: 2, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `rapidmoviez` | `release_group_ddl` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `psarips` | `release_group_ddl` in `ddl-sources.json` | `unknown` | `confirmed` |
| `filemood` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `idope` | `sources` in `torrent-sources.json` | `confirmed` | `blocked-from-ci` |

Notes:

- `animeonsen` (anime-sources.json): https://animeonsen.xyz redirects to https://www.animeonsen.xyz/ (catalog url left as-is; confirm before editing)
- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `anidl` (ddl-sources.json): https://new.anidl.org redirects to https://anidl.org/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-11-08 13:55 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 12, `confirmed`: 48, `error-500`: 2, `unknown`: 5.

| id | file | was | now |
|---|---|---|---|
| `animeonsen` | `api_backed` in `anime-sources.json` | `blocked-from-ci` | `confirmed` |
| `kurozora` | `metadata_and_quality` in `anime-sources.json` | `blocked-from-ci` | `confirmed` |
| `rapidmoviez` | `release_group_ddl` in `ddl-sources.json` | `confirmed` | `blocked-from-ci` |
| `psarips` | `release_group_ddl` in `ddl-sources.json` | `blocked-from-ci` | `unknown` |
| `kayoanime` | `anime_ddl` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `anidl` | `anime_ddl` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `scnlog` | `warez_scene` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `bandcamp` | `legal_api` in `music-sources.json` | `blocked-from-ci` | `confirmed` |
| `mangafire` | `manga` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `weebcentral` | `manga` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `mangago` | `manga` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `comicbookplus` | `comics` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `novelfire` | `lightnovel` in `reading-sources.json` | `blocked-from-ci` | `confirmed` |
| `filemood` | `sources` in `torrent-sources.json` | `confirmed` | `blocked-from-ci` |
| `torrentquest` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `rarbgdump` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `developify` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `torrentdownload` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |

Notes:

- `animeonsen` (anime-sources.json): https://animeonsen.xyz redirects to https://www.animeonsen.xyz/ (catalog url left as-is; confirm before editing)
- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `anidl` (ddl-sources.json): https://new.anidl.org redirects to https://anidl.org/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `idope` (torrent-sources.json): https://idope.se redirects to https://bastacasinonutanspelpaus.net/ (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-11-01 13:50 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 26, `confirmed`: 35, `error-500`: 2, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `rapidmoviez` | `release_group_ddl` in `ddl-sources.json` | `blocked-from-ci` | `confirmed` |
| `lucida` | `stream_rippers` in `music-sources.json` | `confirmed` | `blocked-from-ci` |
| `filemood` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `btdigg` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `unknown` |
| `rustorka` | `sources` in `torrent-sources.json` | `unknown` | `blocked-from-ci` |

Notes:

- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `idope` (torrent-sources.json): https://idope.se redirects to https://bastacasinonutanspelpaus.net/ (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-10-25 12:05 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 27, `confirmed`: 34, `error-500`: 2, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `miruro` | `api_backed` in `anime-sources.json` | `blocked-from-ci` | `confirmed` |
| `rapidmoviez` | `release_group_ddl` in `ddl-sources.json` | `confirmed` | `blocked-from-ci` |
| `hi10anime` | `anime_ddl` in `ddl-sources.json` | `unknown` | `confirmed` |
| `smbc` | `comics` in `reading-sources.json` | `confirmed` | `error-500` |
| `wuxiaclick` | `lightnovel` in `reading-sources.json` | `error-500` | `confirmed` |
| `filemood` | `sources` in `torrent-sources.json` | `confirmed` | `blocked-from-ci` |
| `idope` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `confirmed` |
| `rustorka` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `unknown` |

Notes:

- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `idope` (torrent-sources.json): https://idope.se redirects to https://bastacasinonutanspelpaus.net/ (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-10-18 11:46 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 28, `confirmed`: 33, `error-500`: 2, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `hi10anime` | `anime_ddl` in `ddl-sources.json` | `confirmed` | `unknown` |
| `lucida` | `stream_rippers` in `music-sources.json` | `blocked-from-ci` | `confirmed` |
| `wuxiaclick` | `lightnovel` in `reading-sources.json` | `confirmed` | `error-500` |
| `rustorka` | `sources` in `torrent-sources.json` | `unknown` | `blocked-from-ci` |

Notes:

- `seadex` (anime-sources.json): https://releases.moe redirects to https://seadex.moe/ (catalog url left as-is; confirm before editing)
- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

### 2026-10-11 13:35 UTC

Probed **67** catalog urls from a GitHub runner. `blocked-from-ci`: 28, `confirmed`: 34, `error-500`: 1, `unknown`: 4.

| id | file | was | now |
|---|---|---|---|
| `khinsider` | `legal_api` in `music-sources.json` | `confirmed` | `blocked-from-ci` |
| `idope` | `sources` in `torrent-sources.json` | `confirmed` | `blocked-from-ci` |
| `torr9` | `sources` in `torrent-sources.json` | `error-500` | `confirmed` |
| `rustorka` | `sources` in `torrent-sources.json` | `blocked-from-ci` | `unknown` |

Notes:

- `rutracker` (torrent-sources.json): https://rutracker.org redirects to https://rutracker.org/forum/index.php (catalog url left as-is; confirm before editing)
- `torr9` (torrent-sources.json): https://torr9.net redirects to https://tr4ker.net/ (catalog url left as-is; confirm before editing)
- `erai-raws` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`
- `acgnx` (torrent-sources.json): kept `community` (community-vouched); CI saw `blocked`

<!-- END AUTOMATED-SCANS -->


## 2026-10-03 — verified content completeness additions

Added three installable definitions, bringing the synchronized catalog to 88:
ComicFury (public creator-hosted full page images), HiAnime (configured exact-episode
ZokoAnime HLS resolution), and Waveform (publisher RSS with complete audio episodes).
Repository research used pinned keiyoushi and ani-cli contracts; implementation is
independent Opal GPL-3.0 code. Real response/media probes and limitations are recorded
in Opal `data/source-research.json` and `docs/browse-sources.md`. A definition remains
inactive until installed, and its existence does not guarantee provider uptime.


## 2026-10-04 — verified public webcomics

Added xkcd and SMBC definitions (90 total), with independent bounded archive/RSS
search and full main-image reader in Opal. xkcd archive+JSON+image and SMBC
RSS+work+image probes succeeded; image transfers were limited to1024bytes.
Original KHInsider albums403, Manganato403, AnimeParadiseAPIunverified, not added.
Detailed pinned GitHub provenance and limits are in Opal data/source-research.json.
