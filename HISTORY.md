# Stall Menus: project history

This file is a chronological record of the repository, built from the full git log on `main` (21 commits, 2026-07-27 only). Times are in the author's local time (+08:00).

## Summary

- **What the repo holds:** two stall folders, `stall-1/` and `stall-2/`. Each has a `menu.jpg` and a `version.json`.
- **Current state (`main`):**
  - `stall-1/version.json` is `{"version": 2}`.
  - `stall-2/version.json` is `{"version": 3}`.
- **Activity:** all commits are from one author, `macmelvin`, within about 40 minutes on 2026-07-27. There have been no commits since.
- **No code, README or changelog:** the repository contains no source code, no README and no earlier history document. Everything below is inferred from file operations and commit messages.

## Timeline: 2026-07-27

### Setup: first menu images (15:47 to 16:05)

- **15:47** `a6d1b81`: Added `menu.jpg` at the repository root. This is the first commit.
- **16:02** `36b5e64`: Deleted the root `menu.jpg`.
- **16:05** `176d334`: Added the per-stall layout. `stall-1/` and `stall-2/` each got a `menu.jpg` and a `version.json` set to `{"version": 1}`.

### Uploading and renaming stall images (16:12 to 16:21)

- **16:12** `9534bce`: Uploaded a WhatsApp image into `stall-1/`.
- **16:13** `f9f7a4e`: Deleted `stall-1/menu.jpg`.
- **16:16** `6849401`: Commit titled "Add files via upload" with no file changes (empty).
- **16:16** `97f6ef8`: Uploaded a WhatsApp image into `stall-2/`.
- **16:18** `a734709`: Renamed the `stall-1` WhatsApp image to `staff-1`. The commit message is just "stall-1".
- **16:18** `c16adfd`: Renamed `staff-1` to `stall-1`.
- **16:18** `1f6b7ab`: Renamed the `stall-2` WhatsApp image to `stall-2`.
- **16:19 to 16:21** `b9283c5`, `03a068a`, `06e9726`: Gave the images extensions and renamed them to `menu.jpg` in `stall-1/`.
- **16:21** `8695041`: Deleted `stall-2/menu.jpg`.

### Versioning (16:22 to 16:24)

- **16:22** `f8925a3`: Renamed the `stall-2` image to `menu.jpg`.
- **16:22** `e19cdf2`: `stall-1/version.json` went from 1 to 2.
- **16:22** `d76a581`: `stall-2/version.json` went from 1 to 2.
- **16:24** `701aaf0`: Deleted `stall-2/menu.jpg` again.
- **16:24** `4a6ab4c`: Uploaded the `stall-2` WhatsApp image again.
- **16:24** `5e31894`: Renamed that image to `menu.jpg`.
- **16:24** `8b27d3e`: `stall-2/version.json` went from 2 to 3. This is the last commit.

## State at HEAD

| Path | Contents |
| --- | --- |
| `stall-1/menu.jpg` | Menu image for stall 1 |
| `stall-1/version.json` | `{"version": 2}` |
| `stall-2/menu.jpg` | Menu image for stall 2 |
| `stall-2/version.json` | `{"version": 3}` |

## Gaps and open questions

- **What reads `version.json`:** the repository does not say. The version number probably tells some consumer when a menu has changed, but nothing here confirms it.
- **Why menus were re-uploaded:** several menus were deleted and re-added. The repo does not say whether these were corrections or replacements.
- **Commit messages:** many are default GitHub upload or rename messages, and one commit (`a734709`) is titled "stall-1" but actually renames a file to `staff-1`.
- **Empty commit:** `6849401` changes nothing.
- **Dates:** the last commit is from 2026-07-27. Nothing has changed since.

## Keeping this file current

Add a new entry under a dated heading for each change set, newest last. Include the commit hash, the change, and any reason the commit message doesn't give. Update the summary and the state table when `version.json` or the menu images change.
