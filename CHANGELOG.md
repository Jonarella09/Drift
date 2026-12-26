# Changelog

## Build 105　·　Safer updates and transfers

25 December 2026　·　Windows x64

| Change | What it means |
| --- | --- |
| **New** | Read signed release notes before downloading. Choose **Later**, **Skip this build** or **Download & install**. |
| **Improved** | Drift opens the new build for a test run before replacing the app. A failed startup keeps or restores the previous build. |
| **Fixed** | If Windows briefly locks a file at the end of a download, Drift retries the final folder rename. |

**First upgrade from 103 or earlier** — Close Drift and open the new EXE in a writable folder. Keep your previous EXE for this first switch. You can also use the signed package in the old updater, which predates the startup test. Your contacts and queue stay in your Windows profile.

**Already using 104?** Open **Settings → Updates → Check now**. After an installation, the previous version stays beside the app as a `.previous.exe` backup. If the new app fails to start or exits abnormally in the first 15 seconds, Drift attempts to restore the earlier version.

## Build 104　·　Updates on your terms

25 December 2026　·　Windows x64

| Change | What it means |
| --- | --- |
| **New** | A notification opens signed release notes with the download size. Check automatically, come back later or skip one build. |
| **Improved** | A test window opens and reads your saved queue before the app switches versions. |
| **Fixed** | If the replacement fails to launch or crashes in the first 15 seconds, Drift attempts to restore and reopen the old build. |

## Build 103　·　Liquid glass

- **New** — Stop preparation, cancel a send or discard an incomplete download after confirmation.
- **Improved** — Clear, Tinted and Solid backgrounds. The liquid follows the pointer and eases into the latest transfer progress.
- **Fixed** — Cancellation survives a disconnect and syncs when both PCs reconnect on compatible versions.

## Build 102　·　Direct connections

- **New** — Internet contacts try a direct route first, with an encrypted relay available when necessary.
- **Improved** — A route label shows which connection is carrying the transfer.
