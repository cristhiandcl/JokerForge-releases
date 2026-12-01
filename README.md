# JokerForge releases

Public installers, release notes and video guides for JokerForge. This repository hosts downloads; application source development is maintained separately.

## Current tester release

[Mac beta.23](https://github.com/cristhiandcl/JokerForge-releases/releases/tag/v0.19.0-beta.23) adds M4 CLI readiness, usage/context diagnostics, redacted support export and portable session history. [Windows beta.22](https://github.com/cristhiandcl/JokerForge-releases/releases/tag/v0.19.0-beta.22) remains the current public Windows build. Windows and Linux beta.23 candidates are private while installed acceptance continues.

- [Mac Apple silicon beta.23 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.23/JokerForge-0.19.0-beta.23-arm64.dmg): macOS 26 or later; Developer ID signed, Apple notarized and stapled.
- [Mac beta.23 checks ZIP](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.23/JokerForge-Beta23-Mac-Checks.zip): extract all four files and run Run-Mac-Checks.command. Expected: 43 passed, 0 failed, using disposable fixtures.
- [Windows x64 beta.22 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.22/JokerForge-0.19.0-beta.22-x64-Setup.exe).
- [Windows ARM64 beta.22 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.22/JokerForge-0.19.0-beta.22-arm64-Setup.exe).
- [Windows beta.22 checks ZIP](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.22/JokerForge-Beta22-Windows-Checks.zip): extract all seven files and run Run-M4.4-Checks.cmd. Expected: 27 PASS, 0 FAIL.

Mac users can use Check for Updates. Windows installers remain unsigned manual prereleases; signing and automatic updates are deferred. Quit the current app, install over it and reopen the existing workspace without uninstalling or resetting credentials. No Intel Mac or native Ubuntu desktop installer is included. A previously disabled Mac updater may require a one-time DMG replacement without deleting app data.

For an expired Claude login, use Settings > Harnesses for the same host used by the chat, then its subscription sign-in flow and Open local setup for the managed local host. Sign in again, then return to the same chat. A subscription login does not require a vault/password reset.

About JokerForge > Terminal command retains explicit optional user PATH setup. After enabling it and reopening the terminal, use jokerforge version, jokerforge session list or jokerforge quickstart. JSON/JSONL, offline help and opt-in completion remain supported. Modern connected commands use an existing server and never start or unlock one implicitly.

Full regression/E2E, package integrity and Mac Apple trust passed. Installed beta.23 owner acceptance remains separate; native Windows standard-user and physical ARM64 acceptance are unverified. See release notes and manifests for exact scope and download identities.

## Guides and demos

Open **Help → JokerForge Help** in the app for 26 bundled topics that work offline, including dedicated Claude Code, Codex and Antigravity guides. Choose a walkthrough inside Help and press Play to stream it. Movies require Internet and are not bundled in installers; downloads remain available.

- [Start on macOS](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.9/JokerForge-macOS-start.mp4).
- [Start on Windows](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.9/JokerForge-Windows-start.mp4).
- [Daily workflow](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.9/JokerForge-daily-workflow.mp4).
- [All 17 videos with English captions, transcripts and chapters](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.9/JokerForge-video-guides-beta.9.zip).

Fourteen focused clips cover sessions, regular projects, agent crews, harness settings, model connections and agents, shared MCPs, skills, plugins, browser previews, Git, usage/context, automation/Inbox, notifications and updates/diagnostics. Find each clip and its related reading guide in Help.

The videos demonstrate real controls and local tool operations with scripted model replies and controlled setup/update states. Windows setup footage is a renderer demonstration, not native Windows acceptance. Account sign-in and provider terms must be completed locally by each user.

## Updates and support

On the Mac, use **About → Check for updates** or **Settings → Desktop → Updates**, review what's new, download the update and choose **Restart now** or **Later**. Restart now restarts JokerForge, not the computer. Automatic update discovery also checks at app startup and periodically. Windows testers currently replace the app with the matching manual installer.

Select a real recent issue in About to preview its safe category and delivery state. Local history remains separate from the upload queue. Diagnostic exports can be reviewed and saved locally. Private coded error reporting is optional and starts disabled; it is separate from sharing a diagnostic export. Do not post credentials, private conversations or diagnostic bundles in this public repository.

JokerForge builds on Omnigent and other open-source components. Release packages include applicable notices and corresponding source materials. See each release's SHA256SUMS and manifest to identify its exact downloads.
