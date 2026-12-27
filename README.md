# Genshin Build Checker (Claude skill)

A skill for Claude that looks at your real Genshin Impact builds on HoYoLAB, compares them to the Genshin Impact Helper Team's guide, and writes you a report with fixes.

## What you get

- Your top 10 fixes, ranked by impact
- Free fixes first (unleveled weapons, +0 artifacts, broken sets)
- A check of weapons, sets, main stats, and crit for each character
- Which domains to farm first

## What you need

- A Claude account with skills and code execution turned on
- The [Claude in Chrome](https://claude.ai/chrome) extension
- To be logged in to [HoYoLAB](https://www.hoyolab.com) in Chrome, with your Battle Chronicle turned on
- Your Genshin UID and server

## How to install

1. [Download genshin-build-checker.zip](https://github.com/teapotcomet/genshin-build-checker/releases/latest/download/genshin-build-checker.zip). Don't unzip it.
2. In Claude, go to **Plugins > Add > Upload plugin**.
3. Pick the zip.

## How to use it

Start a new chat and say:

> Check my Genshin builds

Claude will ask for your UID, server, and which characters to check. Start with 3 to 5 characters, since checking everyone takes a while and uses more of your Claude limit.

## Privacy

The skill uses the HoYoLAB login already in your browser. It never asks for your password, and it only reads your data. It doesn't change anything on your account. What it reads goes into your own Claude chat.

## Good to know

- It reads HoYoLAB the same way the Battle Chronicle page does, not through an official public API. It can break if HoYoLAB changes.
- Claude can make mistakes. Check the guide before you spend a lot of resin.

## Credits

Build recommendations come from the [Genshin Impact Helper Team](https://genshin-impact-helper-team.github.io/genshin-builds/en). All credit for the guide goes to them. None of their guide pages are copied here. The skill reads their public site when you run it.

This is an unofficial fan project. It is not affiliated with or endorsed by the Genshin Impact Helper Team, HoYoverse, or Anthropic. Genshin Impact belongs to HoYoverse.
