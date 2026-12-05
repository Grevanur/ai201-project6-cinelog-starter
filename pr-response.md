# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used Claude throughout this project for orientation and pair-programming: to understand `services/collection_service.py`'s exact deduplication/error pattern before writing the watchlist equivalent (Comments 1-2), to draft and stress-test the Comment 4/5 design arguments (grounded in this codebase's own conventions — the `/collection` "newest first" order and the app's community-discovery identity), and to work through resolving the `models.py`/`.gitignore` rebase conflicts for Comment 6. Claude also helped me diagnose an environment issue (pytest resolving to a global install instead of my venv) and catch a mistake I made pasting relationship code that created duplicate class definitions in `models.py`. Claude did not make the design decisions in Comments 4-5 for me — both are grounded in this specific app's documented conventions rather than generic advice.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` convention used by `add_to_collection()`, `remove_from_collection()`, and `get_collection()`. Updated the one call site in `routes/watchlist/watchlist.py`.
**How I verified:** Searched the project for remaining references to `save_to_watchlist` to confirm none were left, then ran the full test suite.

## Comment 2 — Deduplication
**What I did:** Added a check in `add_to_watchlist()` that queries for an existing `WatchlistEntry` with the same `user_id`/`film_id` before inserting. If one exists, raises a new `AlreadyInWatchlistError`, mirroring `add_to_collection()`'s `AlreadyInCollectionError` pattern exactly (query-first check, not a DB constraint).
**How I verified:** Added `test_add_to_watchlist_duplicate_raises`, confirming a second call with the same film raises the error and that only one row exists in the database afterward.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` with `test_add_to_watchlist_nonexistent_film_raises`, following the exact fixture and assertion structure of `test_add_to_collection_nonexistent_film_raises` in `test_collection.py`. Per CONTRIBUTING.md's stated minimum ("a test for the happy path, a test for duplicate/conflict handling, a test for a nonexistent ID"), I also added tests for the happy path (`test_add_to_watchlist_creates_entry`), sort order (`test_get_watchlist_returns_newest_first`), and the `remove_from_watchlist` stretch feature (`test_remove_from_watchlist_removes_entry`, `test_remove_from_watchlist_nonexistent_entry_raises`).
**How I verified:** `pytest tests/test_watchlist.py -v` — all 6 tests pass; full suite (`pytest tests/ -v`) passes with 10/10.

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default.
**Reasoning:** CineLog is a community film-tracking app — the collection feature exists specifically so users can see what others are watching. A watchlist that defaults to private would sit outside that social model and lose most of its discovery value unless every user remembered to flip a setting on.
**Tradeoff acknowledged:** A watchlist reveals current intent (what someone is about to watch) rather than history (what they've already watched) — some users may see that as more sensitive than a collection entry. Rather than reduce the feature's social value for everyone by defaulting to private, I added a `public` parameter to `add_to_watchlist()` (stretch feature) so anyone who wants a private entry can opt out per-item, while the default stays aligned with the app's stated social/discovery identity.

## Comment 5 — Sort order
**My position:** Sort by date-added, descending (newest first).
**Reasoning:** This matches `/collection/<user_id>`, which the README documents as "newest first," and which `get_collection()` implements via `order_by(CollectionEntry.date_added.desc())`. Keeping both endpoints consistent avoids confusing behavior for anyone building against this API.
**Engagement with reviewer's point:** The reviewer's instinct is correct — a watchlist's purpose is "what do I want to watch next," so the most recently added film is usually the most relevant one to surface first. Alphabetical order actively works against that: a film added seconds ago could sort to the bottom of a long list. Implemented via `order_by(WatchlistEntry.date_added.desc())`, mirroring `get_collection()`'s exact pattern.

## Comment 6 — Rebase
**What conflicted:** `main` had merged a refactor migrating `Film.id` from `Integer` to a UUID string (`String(36)`), with `CollectionEntry.film_id` updated to match. My branch's `models.py` still had `Film.id` as `Integer`, and my `WatchlistEntry.film_id` was also still `Integer`. There was a second, smaller conflict in `.gitignore`, since both branches independently added one.
**How I resolved it:** Ran `git fetch origin` then `git rebase origin/main`. For the `models.py` conflict, kept `main`'s UUID-based `Film.id`/`CollectionEntry.film_id` columns and updated `WatchlistEntry.film_id` to `String(36)` to match, while keeping my `watchlist_entries` relationship additions on `User` and `Film`. For `.gitignore`, merged the one extra line (`.pytest_cache/`) from `main`'s version into mine. Two of my original commits (an earlier duplicate-class fix, and my original `.gitignore` commit) were automatically dropped by git during the rebase since their changes were already fully incorporated into the resolved conflict — expected behavior, not data loss.
**How I verified no conflict remains:** `pytest tests/ -v` passes (10/10) post-rebase, confirming the UUID-based watchlist code works end to end. `git log --oneline origin/main..HEAD` shows only my own commits with no merge commits.

**Screenshot of `git log --oneline`:**

![git log --oneline showing conventional commits with no merge commits](docs/commit-history.png)


---

## PR Description

**What this feature does:** Adds a watchlist feature to CineLog, letting users save films they intend to watch — distinct from the existing collection, which tracks films already watched. Includes a `WatchlistEntry` model, `add_to_watchlist()` / `get_watchlist()` / `remove_from_watchlist()` service functions, and REST endpoints (`GET /watchlist/<user_id>`, `POST /watchlist/<user_id>/add`, `DELETE /watchlist/<user_id>/remove`).

**Design decisions made:**
1. **Default visibility:** Watchlist entries default to `public=True`, consistent with CineLog's community/discovery model, with an optional `public` parameter for users who want a private entry.
2. **Sort order:** Watchlists are sorted by date-added descending (newest first), matching the existing `/collection` endpoint's convention.

**How to manually test:**
```bash
python app.py

# Add a film to a watchlist
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_uuid>"}'

# View a watchlist (newest first)
curl http://127.0.0.1:5000/watchlist/<user_id>

# Confirm dedup: repeat the POST above with the same film_id — should return an error, not a duplicate
# Confirm removal (stretch feature):
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
  -H "Content-Type: application/json" \
  -d '{"film_id": "<film_uuid>"}'
```
Or run `pytest tests/ -v` for automated coverage (10 tests, covering collection + watchlist).
