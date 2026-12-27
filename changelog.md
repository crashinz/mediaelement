# Changelog

## Custom audio player · 2026-12-26

### Page integration

- Bundle jQuery 3.7.1 and its MIT license. The example loads both scripts locally for offline audio playback.

- Read the quoted YouTube URL from `--youtube-link` and assign it to the `video/x-youtube` source before startup.
- Read dimensions from CSS and pass them to `.player()` as pixel values.
- Match the page color or use a transparent player base when a background image is configured.
- Add a generic demo with a local file picker, live accent control and standalone fallback. Document direct MP3 setup.

### Controls and styling

- Replace stock sprite controls with CSS shapes, gradients and text symbols in `Generic.css`.
- Expose settings for play and pause shapes, replay and overlay sizes, time display, progress, buffering, spinner, volume, focus and seek tooltip.

### JavaScript and distribution

- Rename the public constructor from `MediaElementPlayer` to `player` on window and mejs. Change the jQuery plugin, stored instance key and auto-initialization call from `mediaelementplayer` to `player`.
- Retain the 4.2.8 engine, including direct audio files, YouTube, looping and autoplay.
- Ship the custom files in `player/` with a readable bundle. Retire the stock distribution, demo, Flash assets and legacy packaging from this branch.

[Original files and tooling](https://github.com/crashinz/mediaelement/tree/85f448435b19ecddd27fa38ba38f022ddcd91eda) · [Earlier version history](https://github.com/crashinz/mediaelement/blob/85f448435b19ecddd27fa38ba38f022ddcd91eda/changelog.md)
