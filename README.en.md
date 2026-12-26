# LILY Repository Sync Governor

An AI assistant skill that keeps all your code repositories consistently named, safely synced with GitHub, and ready to publish or sell when you choose.

![Version](https://img.shields.io/badge/version-3.3.1-blue) ![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-informational) ![License](https://img.shields.io/badge/license-commercial-lightgrey)

> This is a product page. This repository contains **no source code** and no installer. Tiếng Việt: [README.md](README.md)

## What it does

You chat with an AI (Claude, OpenAI Codex or Google Antigravity); the skill runs Git and GitHub commands for you, under clear rules:

- **Machine check:** Python, Git, GitHub CLI; opens a GitHub sign-in window so you sign in yourself.
- **Brand-based vault tree:** 6 template vaults (commercial, internal, server, resources, archive…) with a recommendation on where each asset belongs.
- **Unique product numbers:** numbered by range per type (skill, tool, kit, server), consistent repository names `[<LABEL>_]<BRAND>_<NO>_<Name>`.
- **Safe Local ↔ GitHub sync:** check → plan → execute; never force-pushes; scans for secrets, oversized files and junk folders before pushing.
- **Locked push and pull target:** a plan made for one repository can only be pushed to that repository; pulls only come from the repository of the open folder. On any mismatch the skill stops, sends and pulls nothing, and says what differs.
- **Short-named public repositories:** push repositories such as `my-tool` in a public organization you have declared for a product.
- **Pre-push report:** the AI shows "what will be pushed, what was checked, how to roll back" and pushes only after you agree.
- **Repository audit:** reads all your GitHub repositories (including organizations you declare) and draws a vault tree, catalog, mismatches and warnings.
- **Google Sheet tracker:** 8 tabs written to your own Google account, or exported as CSV for Excel.
- **Pre-publish check:** scans repository history for 3 publishing modes and only prints the command for you to run; it never makes a repository public on its own.

## Who it is for

- Makers of digital products (AI skills, tools, web apps) with many repositories to keep in order.
- People who want an AI to run Git for them, but still be asked before every push.

## Requirements

- Windows 10/11 (tested). macOS and Linux are not officially tested.
- Python 3.12+, Git, GitHub CLI (`gh`).
- No Python packages needed. Google libraries are only needed to write a Google Sheet directly.
- One of: Claude, OpenAI Codex, Google Antigravity.

## Buy and install

1. Purchase: contact the publisher via the channel in [SUPPORT.md](SUPPORT.md) for a quote and payment instructions.
2. You receive `AGT_032_LILY_Repository_Sync_Governor_TM_v<version>.zip` with a `.sha256` file.
3. Verify the file before extracting (see [SECURITY.md](SECURITY.md)).
4. Extract into your AI platform's skills folder, reopen the chat, type `start`.

## Pricing

| Edition | Use | Updates and support | Price |
|---|---|---|---|
| Commercial (TM) | One buyer, on machines they control | 12 months | Contact us |

## Your data

- Your data (settings, product register, logs) stays on your machine, outside the skill package.
- The skill does not read, print or push secret files (`.env`, keys, tokens).
- The skill never force-pushes, never makes a repository public on its own, never deletes data without asking.
- Google Sheets are created in your own Google account; the publisher has no access.

## Support

See [SUPPORT.md](SUPPORT.md). Version history: [CHANGELOG.md](CHANGELOG.md).

---

Commercial, closed-source software. Terms of use: [EULA.md](EULA.md) · [LICENSE](LICENSE).
© 2026 LILY MOOON NETWORK.
