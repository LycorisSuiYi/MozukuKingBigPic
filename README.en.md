# MozukuKingBigPic

[简体中文说明](README.md)

MozukuKingBigPic is an offline Android image upscaler with **2×, 4×, 8×, and 16×** scaling, batch processing, and built-in editing. Upscaling, previewing, and editing run on your device.

> **Language support:** This documentation is available in English. The current APK's interface and built-in illustrated guide are available in Simplified Chinese only.

## Download and install

- [Download v1.6.4 APK](https://github.com/LycorisSuiYi/MozukuKingBigPic/releases/download/v1.6.4/MozukuKingBigPic-v1.6.4.apk) · [All releases](https://github.com/LycorisSuiYi/MozukuKingBigPic/releases)
- **Requirements:** Android 10 (API 29) or later and an ARM64 (`arm64-v8a`) device.
- **SHA-256:** `1dfe179f4f89fe4c1c400ac37e320b85c03b6e3aeef0e0a9988930fd8bd2ff81`

Verify the checksum before installing. Android may ask you to allow your browser or file manager to install the APK. On first launch, read the user notice and tap **同意并进入** (Agree and enter). Notifications are optional and show processing progress and completion. Export results you want to keep before uninstalling, since uninstalling clears in-app history and settings.

## Features

- **Offline upscaling:** Uses Vulkan GPU inference when available, with CPU fallback. 8× combines a 2× and a 4× pass, while 16× uses two 4× passes.
- **Batch processing:** Select multiple images, set individual scale factors, and add independent jobs while the queue runs. The app processes up to four images concurrently and reduces concurrency when memory is limited.
- **Preview and editing:** Zoom in to inspect details, crop, adjust aspect ratio, rotate, flip, straighten, draw, pick colors, or apply mosaic. You can restore the initial upscale after editing.
- **History and export:** Completed results are stored inside the app. Export individual images or a selection to the system gallery or a location chosen through the system file picker.

## Quick start

1. Tap **选择图片** (Select images) and choose one or more images.
2. Choose a scale factor and tap **开始放大** (Start upscaling). Open **列表** (List) to track each image.
3. To add another job while processing, tap **新增独立任务** (Add independent job), then **继续选择图片** (Continue selecting images). Select the images and scale factor, then start the new job.
4. Tap a completed image to inspect or edit it. Tap **保存图片** (Save image) to export a copy.
5. To stop the queue, tap **释放内存 / 强制中断** (Release memory / Force stop). Completed results remain in the app, and unfinished jobs can be retried.

## Image quality and troubleshooting

- The current model works best on comics, illustrations, line art, and digital paintings. For photos, start at 2× and inspect details such as hair, skin, foliage, and fine textures. AI upscaling can smooth textures or introduce details absent from the original.
- Large images and higher scale factors take longer and use more memory and storage. The app uses a foreground service, though Android background scheduling can affect processing.
- If a completed image is missing from your gallery, export it with **保存图片** (Save image). If completion notifications are missing, check Android notification permissions and the app's completion-notification setting.
- The current release supports ARM64 Android devices. There are no iOS or desktop builds.

## Privacy

The app does not request network access or upload images. If you select a cloud-backed image, its provider handles retrieval. Diagnostic logs cover the most recent six hours and do not include image contents or file paths. Sharing logs is optional.

## Release notes and feedback

See the [v1.6.4 release notes](https://github.com/LycorisSuiYi/MozukuKingBigPic/releases/tag/v1.6.4) for version-specific changes. Report problems through [GitHub Issues](https://github.com/LycorisSuiYi/MozukuKingBigPic/issues) or email `rkriz13@163.com`. Include the app and Android versions, device model, image dimensions, scale factor, and steps to reproduce. Remove personal information before sharing logs.
