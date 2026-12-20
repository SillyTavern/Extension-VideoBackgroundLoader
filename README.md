# Video Background Loader

Use videos as backgrounds in [SillyTavern](https://github.com/SillyTavern/SillyTavern).

SillyTavern can only show images as backgrounds. This extension converts a video to an animated WebP image when you upload it. The conversion runs in the browser with [FFmpeg](https://ffmpegwasm.netlify.app/), so the video is not sent to another service.

## Installation

Requires SillyTavern 1.13.0 or newer.

1. Open the **Extensions** panel and select **Install extension**.
2. Paste this address:

   ```txt
   https://github.com/SillyTavern/Extension-VideoBackgroundLoader
   ```

The download is about 30 MB, because it contains FFmpeg.

## How to use

1. Open the **Backgrounds** panel.
2. Select **Add Background** and choose a video file.
3. Wait until the conversion is finished. The new background then appears in the list.

The extension has no settings.

## Good to know

- Use short clips. Long or large videos can take several minutes, and the resulting image can be much larger than the video.
- The background repeats and has no sound.

## Development

```sh
npm install
npm run build
```

The build writes to `dist/`, which is part of the repository.

## License

* Extension is licensed under the AGPL-3.0 License
* ffmpeg is licensed under the LGPL-2.1 License
* @ffmpeg/wasm is licensed under the MIT License
