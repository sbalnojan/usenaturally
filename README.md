<p align="center">
  <img src="assets/banner.png" alt="Naturally, the Work Launcher for Mac" width="720">
</p>

# Naturally

**The Work Launcher for Mac.** Less searching. Less switching. More working.

Press ⌥ Space, say what you want, press Enter.

<p align="center">
  <img src="assets/naturally-demo.gif" alt="Typing chrome, then google, then gmail, then lock in Naturally" width="640">
</p>

- **Apps:** type a name, a few letters or initials.
- **Files and folders:** type part of the name. No prefix, no mode.
- **Keep going:** press space after Chrome, ChatGPT or Claude and keep typing to open a site in a new tab or start a chat with your question.
- **Lock:** type `lock`.
- It learns what you mean. If `c` is Chrome for you, `c` stays Chrome.

## Status

Naturally is at a very early stage. It is built for one person's daily use first and shared here for testing. Expect rough edges.

## Download

Builds are published under [Releases](../../releases). Requires macOS 13 or later.

1. Download the zip, unzip it and move `Naturally.app` to Applications.
2. Open it. Naturally lives in the menu bar; quit it from there.
3. Press ⌥ Space. If another app already uses that shortcut (Alfred and the ChatGPT app do by default), change it there or open Naturally from its menu bar icon.

The first time it looks for your files, macOS asks for access to Documents, Downloads and Desktop. Naturally reads file and folder names only, never file contents, and nothing leaves your Mac.

## Feedback

- Something broken? [Open a bug report](../../issues/new?template=bug.yml).
- Something missing? [Suggest an idea](../../issues/new?template=idea.yml).

## Source code

Naturally is not open source. This repository holds releases, documentation and feedback; the app's code lives elsewhere. Bug reports and ideas are very welcome; pull requests are not accepted.
