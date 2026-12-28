# Changelog

## Build 114　·　Find Drift in Start

28 December 2026　·　Windows x64

**Open Drift once, then find it from Windows Search.** Build 114 adds a Start menu shortcut automatically for the current Windows account. Press the Windows key and type **Drift**. Windows may take a moment to show the new entry.

* Moved or renamed the EXE? Exit the running copy from the tray and open the new one. Drift updates the shortcut it created.
* A different app's shortcut stays in place. If the name is taken, look for **Drift - Share files**.
* Prefer to keep Drift out of Start? Turn off **Settings → General → Start menu**. Drift remembers this choice.

Save the EXE somewhere you plan to keep it. A desktop shortcut and starting Drift at sign-in remain separate choices.

---

## Build 113　·　Start in the tray

28 December 2026　·　Windows x64

**Start Drift in the tray when you sign in.** Open **Settings → Windows** and turn on **Start with Windows**. It starts off so each person can choose.

* Drift can receive offers in the background. You still decide which files to accept.
* Open Drift from its tray icon or launch the EXE to bring up the full window. A second startup request leaves the running app alone.
* **Close to tray** controls the X button separately. Choose **Exit Drift** from the tray menu to quit for this session.

Keep the EXE in a permanent location. If you move it, switch **Start with Windows** off and back on in the new copy.

---

## Build 112　·　Files first

26 December 2026　·　Windows x64

**Click a friend to send files.** Their name and color stay with the drop area. Open **Messages** or **Shared files** beside their name, and use the back arrow to return. The title bar and empty window areas are easier to drag.

### Quick send on Windows

* **X now keeps Drift running in the tray by default.** Click the tray icon to open Drift, choose a friend for an always-on-top drop window, or select **Exit Drift** to quit. Review the selected files before clicking **Send**.
* **Settings → Windows** lets you change this behavior and enable **Send with Drift** in File Explorer. On Windows 11, right-click a local file or folder and choose **Show more options**. Pick the recipient inside Drift.

### Messages and files

* Click to place the caret, drag to select, undo and redo, or move by word with Ctrl and the arrow keys. In chat, **Shift+Enter** starts a line and **Enter** sends. Messages support bold, italics and inline code. Earlier versions receive line breaks as spaces.
* Review individual photo and video offers in chat. View supported thumbnails after download. Browse batches, file sizes and paths in **Shared files**. Move a verified local download to the Recycle Bin with confirmation. Your friend's original is unaffected.

### Transfer speed and recovery

* **Transfers → select a transfer → Speed details** compares file work, encryption, network waits and verification. Both peers need build 112 for both columns. A long wait can involve either connection, the other PC or a relay.
* Faster checks for active connections and fewer copies in the encrypted transfer path. Speed still depends on the route and both devices.
* Drift checks available space against pending downloads. If space runs low, free up room on the receiving drive and choose **Resume**.

Use **Settings → Updates → Check now** on both PCs to get the new features. Older builds can still exchange files.

---

## Build 111　·　Introduce two friends

26 December 2026　·　Windows x64

**Introduce two friends from a conversation.** All three people need Drift 111 or later. Open **Settings → Updates → Check now**, then let the apps reconnect.

### How to introduce friends

1. Open Luna’s chat and choose **Introduce**.
2. Select Brian, review their display names, then choose **Send introduction**.
3. Luna and Brian each get a separate card in their chat with you. They choose **Review** and then **Connect** or **Decline**.

Both friends must accept and connect within **15 minutes**. Once both cards arrive, you can close Drift. Their new chat and file transfers work independently.

### What gets shared

Each person sees the other’s display name and who introduced them. Drift creates a fresh, one-time invitation. Your private nicknames, chat history and existing connection keys stay private.

Only accept introductions from someone you trust. Direct connections may reveal your IP address to the other person. **Delivered** confirms that the card arrived. Decisions are private, so if one friend declines, the other may see **Waiting** until the invitation expires.

### Messages and links

This build includes the new conversations from 110. Select a friend to reply, open **Links** for shared addresses, or use **Copy all** to copy a message’s links one per line. Regular messaging still works with friends using 109 or later.

## Build 110　·　Conversations with friends

26 December 2026　·　Windows x64

**Click a friend to read and reply.** Saved messages from build 109 appear in the conversation automatically. Open **Settings → Updates → Check now** to get the new layout.

### Messages have their own place

- Press **Enter** or choose **Send** in a conversation to reply immediately. In **Send files**, sending text alone still asks for confirmation.
- Pick another friend and come back to your draft. Unsent text and file selections stay with each friend until you close Drift.
- **Messages** and **Transfers** show separate counts for unread messages and file offers. Drop a file onto a conversation to share it with that friend.

### When someone sends several links

The first three distinct addresses each get a **Copy** button. **Copy all** puts all the links from that message on the clipboard, one per line. Select **All 6 links** on a six-link message to see the full list.

Choose **Links** beside a friend's name to browse addresses from both of you, including links in file notes. Select a row to read its original message. Drift never opens shared links automatically.

### Compatibility

Both people need Drift 109 or later to exchange messages. You can use the new conversation view in 110 while a friend stays on 109. Your history stays on this PC. **Delivered** means the other app saved the message.

## Build 109　·　Messages and links

25 December 2026　·　Windows x64

**Both people need Drift 109 or later to exchange standalone messages.** Open **Settings → Updates → Check now** to get this build. Keep using your existing friends list.

### Share a thought or a link

1. Pick a friend. Type or paste into the note box with no files attached.
2. Choose **Send**, review the recipient and the text, then select **Send message**.
3. Your friend opens **Transfers → Receiving** and chooses **Copy message** or **Copy link**. Arrows switch between links. For a note attached to files, choose **View note**.

Drift never visits received links automatically. Messages wait on the sender’s PC until both copies connect. **Delivered** means the receiving app saved the message. There are no read receipts.

### Sharing across versions

Open the three dots next to a friend to see their last reported build and supported features. Earlier versions show **Build not reported** and can still exchange files with attached notes. If the apps have no protocol in common, Drift pauses sharing and recommends updating.

### Credits

Find **Credits** at the bottom of **Settings → General**. Built with Blood and [Haivision SRT](https://www.haivision.com/products/srt-secure-reliable-transport/), with visual inspiration from Leech. Thanks to [Magic Wormhole](https://magic-wormhole.readthedocs.io/en/latest/transit.html) for the transit relay, [Cloudflare](https://developers.cloudflare.com/realtime/turn/) for STUN and [GitHub Releases](https://github.com/Jonarella09/Drift/releases) for release hosting.

## Build 108　·　Drift in your color

25 December 2026　·　Windows x64

**Already on build 107?** Open **Settings → Updates → Check now**. Choose **Download & install** when ready, or **After transfers** if you have a transfer in progress. Drift checks the new window before switching and keeps the previous version beside the app.

### Find Drift again

In **Settings → General**, choose **Add to desktop**, **Add to Start menu**, or both. Once you add it to Start, press the Windows key and type **Drift**.

Both shortcuts point to the same app. The in-app updater keeps that location. Keep the EXE in a writable folder you plan to use long term. Moving or deleting it manually can break a shortcut.

### A glass loop in your color

- **A clean silhouette.** The loop stands on its own against light and dark backgrounds, with nine icon sizes from 16 to 256 pixels.
- **A moving waterline.** Watch the loop fill on launch and move with the glass. Switch off **Liquid motion** in **Appearance** for a still logo.
- **Eight themes.** The running window icon and shortcuts follow your color. Windows can cache a pinned icon. The standalone EXE keeps the Ruby mark.

## Build 107　·　Updates that wait for you

25 December 2026　·　Windows x64

**Already on build 106?** Open **Settings → Updates → Check now**. The existing updater will show 107. Finish active transfers before installing this release. The new scheduling controls apply to updates you install **from 107 onward**.

| Your choice | What happens |
| --- | --- |
| **After transfers** | Confirm once, then leave Drift open. It waits for transfers to finish or be canceled, counts five quiet seconds, tests the new window and restarts. A new transfer or input restarts the timer. |
| **Later** | A shortcut stays in the title bar. You decide when to return to the update. |
| **Skip this build** | Drift hides the reminder for this version. You can still find it in Settings. |

If Drift is waiting, check for paused transfers, sends awaiting approval or an unsent draft. Closing the app cancels the scheduled install.

### A smoother send screen

- **Transfer history** shows the local date and time of verified receipt or confirmed delivery. Existing history without a timestamp stays undated.
- **Liquid motion** fills the main glass on launch, then settles. Buttons react smoothly as you hover, press and release. Turn off Liquid motion in Appearance for an instant opening.
- **Opening another copy** brings the running build forward or offers a switch to the newer one. If the earlier app is busy or the window is ambiguous, Drift lets you close it when ready and retry.

The in-app updater checks a signed package, opens a test window and keeps the previous EXE beside the app after switching.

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
