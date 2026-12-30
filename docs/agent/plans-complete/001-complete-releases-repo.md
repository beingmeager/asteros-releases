# Plan: Stand up asteros-releases as the public home of Android release files

**Skill:** plan d4d9265dbf79e21f564950fcb229898eacdc7874c72b3840a321838e3c048b7d

## Outcomes

17. Release files (APK, web bundle, manifest) are published to a public `asteros-releases` repo, which holds nothing else. The latest APK downloads from its fixed "latest" URL with no sign-in.

## Files Modified

1. README.md

## Proofs

| # | Outcome | Proof |
|---|---|---|
| 17 | Release files only, fixed latest URL | `git ls-files` lists only `README.md` and `plans/` docs; the download check runs in the asteros-android release job (its row 17) - Manual for the repo's contents rule - it is a convention, not code |

## Implementation

### Ticket 1 - README *(delivers Outcome #17)*

*Starts at:* `README.md`

**1.1** `README.md`: one paragraph - this repo holds Asteros Android release files only, published by `asteros-android` CI; the latest APK is at `https://github.com/beingmeager/asteros-releases/releases/latest/download/asteros.apk` and the update manifest at `.../latest/download/latest.json`; nothing else is committed here.

**Files Modified:** `README.md`

## Context

Requested: a place the website can link the Android package from, updated by every app release. A public GitHub Releases repo was chosen over object storage: no new vendor, fixed `latest` URLs. `git init`ed locally on `main` with `origin` set to the public GitHub repo. Runs before the asteros-android plan.

## Out of scope

- Hosting on a custom domain.

## Proceed record

```
 D plans/pending-releases-repo.md
?? plans/inprogress-releases-repo.md
```

## Run record

- T1 GREEN 2026-12-17T09:05:13Z
