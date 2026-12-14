# Photo Sweep

Photo Sweep helps you clean up photos and videos on your Mac. Open a folder and sort its files with a swipe: keep, delete or skip. Nothing is deleted until you empty the trash.

This repository holds only the app builds and release notes. Download the latest version on the [Releases](https://github.com/cr0manty/photo_sweep-releases/releases/latest) page.

## Features

- Swipe through photos and videos, folder by folder, with undo.
- Endless review: every photo and video from a whole disk or folder in one row.
- Find duplicates, including similar photos.
- Find the largest photos and videos to free up space.
- Trash with restore, so nothing is lost by mistake.
- History of reviewed folders and the progress in each.
- Shelf for moving files and folders quickly.
- Convert and compress photos and videos (HEIC, WebP, JPEG, PNG, HEVC, MP4).
- Scan filters: skip file types, folders by name or by path.
- 7 languages: English, Ukrainian, Russian, German, Polish, French, Spanish.

## Requirements

| | |
|---|---|
| macOS | 14.6 or newer |
| Mac | Apple Silicon (M1 or newer) |

Intel Macs are not supported yet.

## Install

1. Download `PhotoSweep-macos.zip` from the [latest release](https://github.com/cr0manty/photo_sweep-releases/releases/latest).
2. Open the zip and move `Photo Sweep.app` to the `Applications` folder.
3. The first time, right-click the app and choose **Open**, then **Open** again.

The app is not notarized by Apple yet, so macOS asks before the first launch. If macOS still says the app is damaged or cannot be opened, run this once in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/Photo Sweep.app"
```

## Updates

The app checks this repository for a new version at start. When one is out, it shows what is new and can install it with one click. You can also check by hand in **Settings → About**.

Beta versions come out as pre-releases here. To get them, choose the **Beta** update channel in **Settings → About**.

## Privacy

- Your photos and videos never leave your Mac.
- App data is stored on your Mac in an encrypted database.
- The app goes online to check for updates, to verify an upgraded status and to send crash reports.
- Crash reports contain no photos, file contents or personal data.
- Logs are sent only when you send feedback from the app yourself.

## Feedback

Use **Settings → Feedback** in the app, or open an [issue](https://github.com/cr0manty/photo_sweep-releases/issues).

---

# Photo Sweep (по-русски)

Photo Sweep помогает разобрать фото и видео на Mac. Откройте папку и разбирайте файлы свайпами: оставить, удалить или пропустить. Ничего не удаляется, пока вы не очистите корзину.

Скачать: страница [Releases](https://github.com/cr0manty/photo_sweep-releases/releases/latest), файл `PhotoSweep-macos.zip`.

Нужно: macOS 14.6 или новее и Mac на Apple Silicon (M1 и новее).

Установка: перенесите `Photo Sweep.app` в «Программы». При первом запуске нажмите правой кнопкой → «Открыть». Если macOS не открывает приложение, выполните в Терминале команду `xattr` из раздела Install.

Обновления приходят сами: приложение проверяет этот репозиторий при запуске.
