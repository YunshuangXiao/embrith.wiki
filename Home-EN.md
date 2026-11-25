<html><head></head><body><h1>Embrith</h1>
<p><a href="https://github.com/yunshuangxiao/embrith/wiki/Home">简体中文</a> | <strong>English</strong></p>
<blockquote>
<p>Embers and Rebirth.</p>
</blockquote>
<p>Embrith runs a self-built Android 7.1.2 container on a jailbroken Kindle, turning the E Ink screen into an Android device that can install apks and is also good for reading.</p>
<p>This wiki is based on main 4.3.0.</p>
<h2>Supported device</h2>
<ul>
<li>Kindle Paperwhite 6 (MT8512, 32-bit armv7l, about 980 MB RAM, 1272x1696 grayscale E Ink), <strong>jailbreak required</strong></li>
<li>Firmware 5.20.1</li>
<li>Not provided: audio and video playback</li>
</ul>
<h2>Main features</h2>

Feature | Description
-- | --
Android apps | Install any apk from Kindle storage; optional dex2oat for faster launch; Chromium 119 WebView
Home and personalization | App grid, widget slots, clock, wallpaper and lock screen picture, selectable bottom bar pages
Library and reading | Built-in library and reader: txt, epub, mobi, azw, azw3, kfx (no DRM), cbz, cbt; no pdf
Reading statistics | Overview, check-in, statistics (monthly heat map)
Network | Wi-Fi, Bluetooth, DNS, SSH / SFTP, MTP
Touch and gestures | Fixed and configurable gestures, quick buttons, front light and color temperature by swiping
Display and refresh | Partial refresh, ghost clearing, invert, contrast, dithering, reading background filter, system fonts
Power and system | Sleep, sleep timer, restart, app management, logs, online and local update


<p>To exit: tap the power button at the top right of the Android home screen and choose exit, or hold the top-left corner for 3 seconds.</p>
<h2>More</h2>
<ul>
<li>Source and issues: https://github.com/yunshuangxiao/embrith</li>
<li>License: GPL-3.0-or-later</li>
<li>Command line: <code>embrith.sh start|stop|restart|status|log|report [minutes]|shell [cmd]|install &lt;apk&gt;|launch &lt;package&gt;</code> and more</li>
</ul></body></html># Embrith

[[简体中文](https://github.com/yunshuangxiao/embrith/wiki/Home)](https://github.com/yunshuangxiao/embrith/wiki/Home) | **English**

> Embers and Rebirth.

Embrith runs a self-built Android 7.1.2 container on a jailbroken Kindle, turning the E Ink screen into an Android device that can install apks and is also good for reading.

This wiki is based on main 4.3.0.

## Supported device

- Kindle Paperwhite 6 (MT8512, 32-bit armv7l, about 980 MB RAM, 1272x1696 grayscale E Ink), **jailbreak required**
- Firmware 5.20.1
- Not provided: audio and video playback

## Main features

| Feature | Description |
|---|---|
| Android apps | Install any apk from Kindle storage; optional dex2oat for faster launch; Chromium 119 WebView |
| Home and personalization | App grid, widget slots, clock, wallpaper and lock screen picture, selectable bottom bar pages |
| Library and reading | Built-in library and reader: txt, epub, mobi, azw, azw3, kfx (no DRM), cbz, cbt; no pdf |
| Reading statistics | Overview, check-in, statistics (monthly heat map) |
| Network | Wi-Fi, Bluetooth, DNS, SSH / SFTP, MTP |
| Touch and gestures | Fixed and configurable gestures, quick buttons, front light and color temperature by swiping |
| Display and refresh | Partial refresh, ghost clearing, invert, contrast, dithering, reading background filter, system fonts |
| Power and system | Sleep, sleep timer, restart, app management, logs, online and local update |

## Guides

- [[Network](https://github.com/yunshuangxiao/embrith/wiki/Network-EN)](https://github.com/yunshuangxiao/embrith/wiki/Network-EN): Wi-Fi, Bluetooth, DNS, SSH / SFTP, MTP
- [[Home, settings and customization](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization-EN)](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization-EN): bottom bar, widget slots, wallpaper and lock screen, settings structure
- [[Library](https://github.com/yunshuangxiao/embrith/wiki/Library-EN)](https://github.com/yunshuangxiao/embrith/wiki/Library-EN): adding book folders, browsing, sorting and grouping, book properties
- [[Reading statistics](https://github.com/yunshuangxiao/embrith/wiki/Reading-Stats-EN)](https://github.com/yunshuangxiao/embrith/wiki/Reading-Stats-EN): overview, check-in, statistics, goals

## Install

1. Copy the release contents (src/) to /mnt/us/embrith/src/ on the Kindle.
2. Copy the scripts in documents/ to /mnt/us/documents/.
3. Run "Embrith Starter" from the Kindle library. It installs the verified package into /mnt/us/system/embrith/ (the previous version is kept for rollback) and starts Android.

## Fixed gestures

| Gesture | Action |
|---|---|
| Swipe down on the right half of the top edge | Pull-down panel |
| Swipe up on the left half of the bottom edge | Go home |
| Swipe up on the right half of the bottom edge | Back |
| Hold the top-left corner for 3 seconds | Menu: restart Embrith, exit Embrith, restart Kindle |
| Press two diagonal corners with two fingers | Screenshot |

To exit: tap the power button at the top right of the Android home screen and choose exit, or hold the top-left corner for 3 seconds.

## More

- Source and issues: https://github.com/yunshuangxiao/embrith
- License: GPL-3.0-or-later
- Command line: `embrith.sh start|stop|restart|status|log|report [minutes]|shell [cmd]|install <apk>|launch <package>` and more