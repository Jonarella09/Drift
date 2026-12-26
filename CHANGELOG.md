# Changelog

## Build 106　·　A clearer view of every transfer

25 December 2026　·　Windows x64

Open **Transfers → Receiving** to review new offers first. Switch to **Sending** to see who has accepted your files. A **Sent** or **Received** label confirms completion.

| Area | What changed |
| --- | --- |
| **Speed** | See live MB/s, Mbps, session average, time left and the active route. Status and speed now have separate spaces. |
| **Connections** | Direct connections get a moment to settle on startup. Both peers can agree to larger batches. An unanswered offer no longer holds up a busy connection for several seconds. |
| **Alerts** | Accept or decline from Drift’s banner. Open the silent Windows notification to review an offer. Customize sound, notifications and taskbar indicators separately. |
| **Friends** | Each friend gets a color. The recipient’s name and color carry through to the drop area and send button. Change their color from the three dots next to their name. |
| **Settings** | Choose from eight colors and four window sizes. Liquid controls fill and drain as you switch options. |
| **Downloads** | Use a default folder or choose where to save each time. New transfer folders include the sender, title and a short ID. The original files and folders stay together. |

### Updating

On **104 or 105**, open **Settings → Updates → Check now**. Review the two pages of notes, then choose whether to install. Drift tests the new window before switching and keeps a `.previous.exe` backup. On **103 or earlier**, close Drift and open the new EXE in a writable folder. Keep your previous copy.

Update both PCs to 106 for the new transfer behavior. Rates come from actual file transfers. Local timing hints can help narrow down a slowdown, but cannot identify a particular internet provider or predict remote speeds.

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
