# MediaElement · Custom audio player

A compact, themeable player for **MP3, other browser-supported audio files and YouTube**. This fork uses a custom version of MediaElement.js 4.2.8.

[Download ZIP](https://github.com/crashinz/mediaelement/archive/refs/heads/master.zip) · [HTML example](player/index.html) · [Player script](player/player.js) · [Styles](player/Generic.css) · [Changelog](changelog.md)

## How this fork differs from MediaElement.js 4.2.8

You can change the track, size and colors in one place at the top of the [HTML example](player/index.html). For example, to reuse the player on a second page, change `--youtube-link` and `--audio-player-text-buttons` in that page’s `:root` block. Both pages can share the same JavaScript and stylesheet.

| Feature | [Original 4.2.8](https://github.com/crashinz/mediaelement/tree/85f448435b19ecddd27fa38ba38f022ddcd91eda) | This fork |
| --- | --- | --- |
| YouTube setup | The demo switches sources with a dropdown and `setSrc()`. | The page reads `--youtube-link` and sets the audio source before the controls appear. |
| Audio bar size | The engine defaults to 400 × 40 pixels. | The example starts at 252 × 30 pixels. The script reads both dimensions from CSS. |
| Control icons | Buttons use the shared `mejs-controls.svg` sprite. | CSS shapes, gradients and text symbols draw the controls without a separate icon file. |
| Colors | The stock stylesheet sets colors on individual controls. | One accent colors the buttons, time, progress and volume. Individual settings let you fine-tune each part. |
| Background | The standard player container has a black background. | The page matches the player to its background color or makes the player base transparent over an image. |
| JavaScript API | `$('audio').mediaelementplayer()` or `new MediaElementPlayer(...)` | `$('audio').player()` or `new window.player(...)` |

**Playback support** comes from the original 4.2.8 engine. It already supported MP3, other browser-supported audio files and YouTube. I use YouTube playback on my live website with this custom audio bar.

## Try it

Extract the ZIP and open **player/index.html**. Choose a local audio file, press Play and use **Control color** to preview a new accent. The file stays on your device. Reload to choose another track.

## Use it on a website

Copy the **player** folder. The [example HTML](player/index.html) includes all the theme settings in its `:root` block. Keep those settings with the stylesheet. The download includes [jQuery 3.7.1](player/jquery-3.7.1.min.js) ([MIT license](player/jquery-LICENSE.txt)), so you can try local files offline. YouTube still requires an internet connection.

For a page one folder below the site root, load the scripts in this order before calling `.player()`. If your page already loads jQuery, skip the first line.

```html
<script src="../player/jquery-3.7.1.min.js"></script>
<script src="../player/player.js"></script>
```

### MP3 and other audio files

For a fixed audio file, use the theme settings from the example and replace its demo markup and scripts with this block. Change the file path to your own. You can add more source elements for alternative formats.

```html
<div class="audio-container">
  <audio id="player2" preload="none" controls loop>
    <source src="audio/track.mp3" type="audio/mpeg">
  </audio>
</div>
<script src="player.js"></script>
<script>
  const styles = getComputedStyle(document.documentElement);
  new window.player(document.getElementById('player2'), {
    audioWidth: parseInt(styles.getPropertyValue('--player-width'), 10),
    audioHeight: parseInt(styles.getPropertyValue('--player-height'), 10)
  });
</script>
```

### YouTube

In the [complete example](player/index.html), set `--youtube-link` to a quoted YouTube watch URL. Leave it empty to use the file picker. The page assigns the URL before initializing the player. Here is the relevant flow with jQuery and `player.js` already loaded.

```html
<audio id="player2" preload="none" controls loop autoplay>
  <source id="youtubeSource" type="video/x-youtube">
</audio>
<script>
  const styles = getComputedStyle(document.documentElement);
  const get = name => styles.getPropertyValue(name).trim().replace(/^["']|["']$/g, '');
  document.getElementById('youtubeSource').src = get('--youtube-link');
  $('#player2').player({
    audioWidth: parseInt(get('--player-width'), 10),
    audioHeight: parseInt(get('--player-height'), 10)
  });
</script>
```

Serve embeds over HTTP or HTTPS. YouTube needs network access and an embeddable video. Browsers may require a click for playback.

## Customize the page

| CSS setting | Effect |
| --- | --- |
| `--player-width`, `--player-height` | Initial size in pixels, defaulting to 252 × 30 |
| `--audio-player-text-buttons` | Accent for text, icons, progress and volume |
| `--background-image` | Quoted image path. The example makes the player base transparent over the image. |
| `--website-bg-color` | Page and player base color when the image path is empty |
| `--player-tooltip-bg`, `--player-tooltip-border`, `--player-tooltip-text` | Seek tooltip colors |

## Source and credits

Use either [player.js](player/player.js) or the [readable bundle](player/player.debug.js). Load only one per page. Avoid other scripts that use the global name `player`.

[JavaScript modules](src/js) · [Original fork snapshot](https://github.com/crashinz/mediaelement/tree/85f448435b19ecddd27fa38ba38f022ddcd91eda)

Based on [MediaElement.js](https://github.com/mediaelement/mediaelement) by John Dyer and contributors. [MIT license](LICENSE).
