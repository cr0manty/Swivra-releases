<div align="center">

![Swivra — Swipe through. Keep what matters.](images/swivra-header.png)

# Swivra

### Swipe through. Keep what matters.

A simple, safe way to organize photos and videos on your Mac.

[Download the latest release](https://github.com/cr0manty/photo_sweep-releases/releases/latest) · [Report an issue](https://github.com/cr0manty/photo_sweep-releases/issues)

</div>

---

## Your media library, under control

Swivra helps you sort photos and videos on your Mac. Choose a disk or folder and review your media with a simple flow: **Keep**, **Move**, **Delete**, or **Skip**. Use **Undo** whenever you change your mind.

Files marked for deletion stay in Swivra's Trash. They are not permanently removed until you empty the trash.

## Screenshots

### Choose a disk

Select the disk you want to review and continue with a folder you have already opened.

![Swivra Disks screen](images/01-disks.webp)

### Review files one at a time

Focus on one photo or video at a time. Keep it, move it, delete it, or skip it. The review screen also shows your decisions and gives you an undo action.

![Swivra review screen](images/02-swipe-review.webp)

### Continue where you left off

History lists folders you have started reviewing and shows the progress and review status for each one.

![Swivra History screen](images/03-history.webp)

### Find duplicate files

Scan a disk for duplicate groups, compare file names and locations, and review extra copies before marking them for removal.

![Swivra Duplicates screen](images/04-duplicates.webp)

## Features

- **Swipe review** — Sort photos and videos folder by folder, with undo.
- **Endless Review** — Browse media from an entire disk or folder in one continuous queue.
- **Duplicate Finder** — Find identical and similar photos.
- **Large Files** — Find the largest photos and videos to reclaim storage.
- **Safe Trash** — Restore marked files before permanently deleting them.
- **Review History** — See reviewed folders and their progress.
- **File Shelf** — Move files and folders quickly.
- **Convert & Compress** — Convert and compress photos and videos: HEIC, WebP, JPEG, PNG, HEVC, and MP4.
- **Scan Filters** — Exclude file types and folders by name or path.
- **7 languages** — English, Ukrainian, Russian, German, Polish, French, and Spanish.

## Requirements

| Requirement | Supported configuration |
|---|---|
| macOS | 14.6 or newer |
| Mac | Apple Silicon (M1 or newer) |

Intel-based Macs are not supported yet.

## Download & install

1. Download the latest macOS build from the [Releases](https://github.com/cr0manty/photo_sweep-releases/releases/latest) page.
2. Open the downloaded archive.
3. Move `Swivra.app` to your **Applications** folder.
4. On the first launch, Control-click (or right-click) Swivra and choose **Open**, then confirm by choosing **Open** again.

Swivra is not notarized by Apple yet, so macOS may ask you to confirm the first launch.

If macOS still reports that the app is damaged or cannot be opened, run this command once in Terminal (adjust the app path if you installed it somewhere else):

```bash
xattr -dr com.apple.quarantine "/Applications/Swivra.app"
```

## Updates

Swivra checks the release repository for new versions at startup. When an update is available, the app displays the release notes and can install it with one click. You can also check manually in **Settings → About**.

Beta versions are published as pre-releases. To receive them, select the **Beta** update channel in **Settings → About**.

## Privacy

- Your photos and videos never leave your Mac.
- App data is stored locally on your Mac in an encrypted database.
- The app connects to the internet to check for updates, verify upgraded status, and send crash reports.
- Crash reports contain no photos, file contents, or personal data.
- Logs are sent only when you explicitly submit feedback from the app.

## Feedback

Use **Settings → Feedback** inside the app, or open a [GitHub issue](https://github.com/cr0manty/photo_sweep-releases/issues).
