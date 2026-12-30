# Smooth Mod

A fork of [Smooth](https://github.com/fursonek/smooth), under the same licence (GPL-3.0; `motion`, `shapes` and `compose` MIT or Apache-2.0).
Based on Smooth 0.7.1 (`0b93af7`), modified since December 2026.

## What is different

- Its own name, so both can be installed: `smooth-mod.exe`, `%LOCALAPPDATA%\Smooth Mod`, `%LOCALAPPDATA%\Programs\Smooth Mod`, its own entries for
  starting with Windows, the Start menu and *Installed apps*.
- Updates come from the releases of `AP007-MOD/smooth-mod`, never from the original.
- Its own connection to Claude Code (`--mod-claude-statusline`), which keeps that of the original going.
- Start begins with the pins of the Start menu of Windows, taken over once by itself. All apps are behind a button beside "Pinned", with a way back.
- The limits of ChatGPT are asked for from the start, with what Smooth has for that since 0.7.0 (*Settings → AI limits → Ask Codex for its limits*
  turns it off; there it is off at first). The Codex that the app of ChatGPT and Codex brings along (`%LOCALAPPDATA%\OpenAI\Codex\bin`) is found too.
  These are the limits the plan has for Codex, not those of ordinary chats.
- A button for Gemini in the panel of the AI limits opens Google's usage page. The numbers are not read: the terms of Google do not allow
  other programs to do that with its sign-in, and accounts have been suspended for it.
- A button on the bar, beside the AI limits, opens the settings of Smooth Mod. It can be moved or taken off like the others.
- Releases are not announced on the Discord server of the original.

Only one of the two can take the place of the taskbar at a time. End the original (`smooth --quit`) before starting this one without `--try`.

## Branches

- `mod`: this version. All changes go here.
- `main`: the original as it was forked, without changes.

The name lives in `APP`, `EXE` and `REPO` (`crates/core`). Texts and translations still say "Smooth" and get the name in `i18n::tr`, so that they can be
merged from the original without conflicts. Texts that only this version has are English and do not go through `tr`.

## Taking over a new version of the original

```
git fetch upstream
git merge <commit of the version>
```

Fetch without `--tags`: a tag `v*` that is pushed here starts a release.
