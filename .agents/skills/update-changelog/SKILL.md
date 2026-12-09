---
name: update-changelog
description: Update the landing page changelog (_pages/changelog.md) with ITAGP Cloud app releases missing from it, using the mobile_cloud release notes in the g33kdev/itagp repo. Use when asked to update, bump or sync the changelog, or add a new app version to it.
---

# Update the changelog from app release notes

`update_changelog.py` (next to this file) does all the work. Run it; don't fetch release notes or edit the changelog by hand.

## Steps

1. Preview what would be added:

   ```sh
   python3 .agents/skills/update-changelog/update_changelog.py --dry-run
   ```

2. If it lists versions to add, run it again without `--dry-run` to write them, then show `git diff _pages/changelog.md`.

3. Report what the script printed to stderr: which versions it added and from which tags, or that the changelog is up to date. Pass on any `warning:` line as is.

## If it fails

The script exits 1 and writes nothing on any error. Report the `error:` line to the user; don't work around it by editing the changelog by hand. Common causes:

- `gh` isn't authenticated, or can't access the private `g33kdev/itagp` repo.
- The changelog has no `## Changelog` heading or no `### **Version X.Y.Z**` entries.
- `pubspec.yaml` at a tag reports a different version from the tag name.
- A tag's `release_notes.json` is missing, has no `en-US` entry, or has a line that isn't a `* ` bullet.

## What the script does

It finds the newest `### **Version X.Y.Z**` in `_pages/changelog.md`, then takes every `mobile_cloud-vX.Y.Z` tag in `g33kdev/itagp` that's newer. Other tags in that repo (`mobile_offline-v*`, `web_cloud-v*`, `vX.Y.Z`) are for other apps and are ignored. For each tag, it:

- reads the `en-US` text from `mobile_cloud/release_notes.json`;
- checks that `mobile_cloud/pubspec.yaml` reports the same version;
- writes the bullets under a `What's New:` line, like the existing entries.

The new entries go under `## Changelog`, newest first. Existing entries are never changed, so running it twice changes nothing.

It warns, but still adds the entry, if a tag's release notes are the same as the previous tag's. That usually means the notes weren't updated for that release (1.3.0 repeats 1.2.0's notes, for example). It also warns, but adds nothing, if the release notes on the default branch differ from the latest tag's, which means a release that isn't tagged yet.
