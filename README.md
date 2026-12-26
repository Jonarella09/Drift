# Drift for Windows

Transfer files and folders directly to a friend. Share a private invite, choose what to send and add a note. The recipient sees the file list before accepting.

**[Download Drift.exe](https://github.com/Jonarella09/Drift/releases/latest/download/Drift.exe)**　·　[Release notes](CHANGELOG.md)　·　[All builds](https://github.com/Jonarella09/Drift/releases)

Windows 10 and 11 · x64 · Portable preview

## First transfer

1. Each person saves the EXE in a writable folder and opens it. No installer is needed.
2. Choose **Add a friend → Copy invite**. Send the invite privately. It works once and expires after 15 minutes.
3. Your friend pastes the invite in **Add a friend** and selects **Connect**. Confirm the name with your friend.
4. Drop a folder onto the friend’s name and choose **Send**. The recipient selects **Transfers → Accept & save**.
5. Keep both PCs awake until you see **Verified**. If the connection drops, reopen Drift on both PCs. Leave the source files and the partial download in place.

## Updates

Starting with build 104, **Settings → Updates** shows the changelog. Drift checks for signed notes when it opens and every six hours while running. Choose **Later**, **Skip this build** or **Download & install**. The app downloads the package only after you confirm. Automatic checks can be turned off.

Drift verifies each package and opens a test window before switching. If the new process fails to launch or exits abnormally in the first 15 seconds, Drift attempts to restore the previous build. After a successful update, a `.previous.exe` copy stays beside the app.

## Before sharing

- This is a preview with no Windows publisher signature. Check the download hash on the release page. Use it for ordinary files with people you trust.
- Internet pairing uses a public rendezvous service. Drift tries a direct connection first and falls back to an encrypted relay. Both peers learn network addresses. The custom protocol has not had an independent security audit.
- **Settings → Notices** contains the bundled licenses. This repository distributes release files and notes only.
