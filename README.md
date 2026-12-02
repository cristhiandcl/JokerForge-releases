# JokerForge releases

Public installers, release notes and video guides for JokerForge. This repository hosts downloads; application source development is maintained separately.

## Current tester release

[JokerForge beta.24](https://github.com/cristhiandcl/JokerForge-releases/releases/tag/v0.19.0-beta.24) includes clear credential setup progress, completed sign-in feedback and the M4 CLI. Existing projects and conversation history are preserved. Explicit sign-in renewal remains available.

- [Mac Apple silicon DMG](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-0.19.0-beta.24-arm64.dmg): macOS 26 or later, signed, Apple notarized and stapled. Check for Updates is available.
- [Windows x64 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-0.19.0-beta.24-x64-Setup.exe) and [Windows ARM64 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-0.19.0-beta.24-arm64-Setup.exe): unsigned manual per-user pilots. Quit normally, install over the existing app and reopen the same workspace without uninstall/reset.
- [Linux CLI x64](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-CLI-0.19.0-beta.24-linux-x64.tar.gz) and [Linux CLI ARM64](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-CLI-0.19.0-beta.24-linux-arm64.tar.gz): Ubuntu 24.04 qualification. Native Ubuntu desktop is M5, not included here.
- [Mac checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-Beta24-Mac-Checks.zip): extract four files, expected 43/0.
- [Windows checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-Beta24-Windows-Checks.zip): extract eight files, double-click Run-M4.4-Checks.cmd normally, expected 33 PASS/0 FAIL.
- [Linux checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.24/JokerForge-Beta24-Linux-Checks.zip): extract six files and follow README.txt, expected 43/0.

Windows x64 owner acceptance is 33/0 with projects/history intact. Native Windows standard-user and physical ARM64 acceptance remain separate; Windows signing/automatic updates are deferred. Mac installed owner acceptance follows the update. No Intel Mac or native Linux desktop installer is included.

For expired harness authentication, use Settings > Harnesses for the chat's host, open local setup and use Renew sign-in or switch accounts. Do not reset the credential vault to renew a subscription login.

About JokerForge > Terminal command offers optional user PATH setup. Connected CLI commands use an existing server and do not start or unlock one implicitly. See the release notes, manifest and SHA256SUMS for exact scope and identities.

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
