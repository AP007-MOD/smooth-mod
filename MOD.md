# Smooth Mod

A fork of [Smooth](https://github.com/fursonek/smooth), under the same licence (GPL-3.0; `motion`, `shapes` and `compose` MIT or Apache-2.0).
Based on Smooth 0.6.1 (`7a1f2c9`), modified since December 2026.

## What is different

- Its own name, so both can be installed: `smooth-mod.exe`, `%LOCALAPPDATA%\Smooth Mod`, `%LOCALAPPDATA%\Programs\Smooth Mod`, its own entries for
  starting with Windows, the Start menu and *Installed apps*.
- Updates come from the releases of `AP007-MOD/smooth-mod`, never from the original.
- Its own connection to Claude Code (`--mod-claude-statusline`), which keeps that of the original going.
- Releases are not announced on the Discord server of the original.

Only one of the two can take the place of the taskbar at a time. End the original (`smooth --quit`) before starting this one without `--try`.

## Branches

- `mod`: this version. All changes go here.
- `main`: the original as it was forked, without changes.

The name lives in `APP`, `EXE` and `REPO` (`crates/core`). Texts and translations still say "Smooth" and get the name in `i18n::tr`, so that they can be
merged from the original without conflicts.

## Taking over a new version of the original

```
git fetch upstream
git merge <commit of the version>
```

Fetch without `--tags`: a tag `v*` that is pushed here starts a release.
