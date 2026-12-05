# JokerForge releases

Public installers, release notes and video guides for JokerForge. This repository hosts downloads; application source development is maintained separately.

## Current tester release

[JokerForge beta.27](https://github.com/cristhiandcl/JokerForge-releases/releases/tag/v0.19.0-beta.27) adds the native Ubuntu desktop, repaired Linux terminal dependencies, GNOME icons and credential setup continuation. Existing projects and conversation histories remain in place.

- [Mac Apple silicon DMG](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-arm64.dmg): macOS 26 or later, signed, Apple notarized and stapled. Use Check for Updates or install the DMG.
- Ubuntu desktop: [ARM64 Debian installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-arm64.deb) for aarch64, or [x64 Debian installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-amd64.deb) for x86_64. Portable desktop archives are also attached to the release. Linux automatic updates are not configured.
- Linux CLI/runtime: [x64 archive](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-CLI-0.19.0-beta.27-linux-x64.tar.gz) or [ARM64 archive](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-CLI-0.19.0-beta.27-linux-arm64.tar.gz). These are separate from the graphical desktop app.
- [Mac checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-Beta27-Mac-Checks.zip): extract four files, expected 43 passed, 0 failed.
- [Linux checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-Beta27-Linux-Checks.zip): extract eight files and follow README.txt, expected 43/0 plus managed terminal fixtures.

Ubuntu 24.04 is the base qualification target. Ubuntu 26.04 ARM64 owner acceptance confirms working sign-in, a Codex response, the correct icon and preserved history. x64 automated desktop checks ran in container emulation; physical x64 and other distributions remain separate. Mac owner acceptance is 43 passed, 0 failed, with existing projects and conversation history intact.

Windows beta.27: [x64 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-x64-Setup.exe), [ARM64 installer](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-arm64-Setup.exe) and [Windows checks](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-Beta27-Windows-Checks.zip). Extract all eight check files and run Run-M4.4-Checks.cmd normally, expected 33 PASS, 0 FAIL. Windows x64 owner acceptance is 33/0 with existing projects/history intact. ARM64 is binary-qualified; physical ARM64 and standard-user acceptance remain separate. Windows installers are unsigned manual per-user pilots, with automatic updates disabled.

All-platform artifact identities are in [the complete manifest](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/JokerForge-0.19.0-beta.27-complete-manifest.json) and [SHA256SUMS-complete](https://github.com/cristhiandcl/JokerForge-releases/releases/download/v0.19.0-beta.27/SHA256SUMS-complete). Earlier metadata is preserved as the initial Mac/Linux publication snapshot.

Quit normally and install over the existing app, then reopen the same workspace. Do not uninstall or reset the vault for an update. For expired harness authentication, use Settings > Harnesses for the chat's host, open local setup and use Renew sign-in or switch accounts.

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
