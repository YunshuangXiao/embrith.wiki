# Home, settings and customization

[简体中文](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization) | **English**

## Page structure

The bottom bar (dock) can hold 7 pages: **Statistics / Check-in / Overview / Home / Reading / Library / Settings**. Swipe left or right between the checked pages; the ends wrap around.

Settings > Personalization > Bottom bar pages: check the pages to show. They are laid out left to right in the order checked, the number in the box is the position, and at least one must remain.

## Home (desktop)

- App grid: choose 4 / 5 / 6 icons per row in settings; spacing adjusts automatically.
- Status bar: Kindle-style. Swipe down on the right half of the top edge to open the pull-down panel.
- The widget area sits above the app grid and is arranged in slots.

![Home](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/home_slots.png)

### Widgets

| Widget | Description |
|---|---|
| Screen time | Day / week (last 7 days); shows "no permission or no data" when nothing is recorded yet |
| Picture | Long-press to choose a picture |
| Text | Custom text, tap to edit |
| Clock | Faces: simple ticks, numbers 1-12, Roman numerals, minimal, dot ticks, plus a digital clock; time zone selectable |
| App shortcut | Long-press to choose an app |
| Quick button | Front light, color temperature, Wi-Fi, Bluetooth, airplane mode, invert, refresh, screenshot, sleep, restart, eject USB, etc. |

### Slot editor

The desktop and the settings home each have a widget area at the top. Sizes include full screen, full width, half-screen vertical strip, half width and so on.

1. Settings > Personalization > Widget settings, choose Desktop widgets or settings widgets.
2. Under "Add widget" pick the type and content; the new widget first goes to the waiting area.
3. Tap a waiting widget, then tap a cell in the preview above; the widget's top-left corner lands on that cell.
4. Tap a placed widget in the preview to select it, then tap another cell to move it. Overlaps are refused.
5. "Put back in the waiting area" or "Delete" as needed. The number of each size is limited by the remaining space.

![Slot editor](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/widget_slot_editor.png)

## Wallpaper and lock screen

Entry: Settings > Personalization > Wallpaper and lock screen picture.

- Desktop wallpaper and lock screen picture are set separately. Options: plain white, a single png / jpg from Kindle, or a folder (random).
- Embrith wallpaper folder: embrith/wallpapers on the Kindle.
- With a folder: the lock screen picture changes randomly on every lock; the desktop wallpaper changes randomly per "Desktop wallpaper switch interval": every time returning to the desktop / every 30 minutes / every hour / every day.
- Fade: 0 to 90 (%), set separately for desktop and lock screen; a larger number is lighter.
- Pictures are cropped to the screen and converted to grayscale; the picker shows thumbnails.
- "Apply to whole desktop" covers Statistics, Check-in, Overview, Home, Reading, Library and the settings home.

![Wallpaper](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/settings_wallpaper.png)

## Settings

Settings has 6 top categories; each page is split into titled groups, and the info icon next to a group title opens an explanation:

| Category | Main content |
|---|---|
| Power | Sleep now, sleep timer, restart Embrith, restart and update, back to Kindle |
| Network | Wi-Fi, Bluetooth, SSH, Local network (see [Network](https://github.com/yunshuangxiao/embrith/wiki/Network-EN)) |
| Display | Display size, system font, font size, color temperature, contrast, dithering, invert, partial refresh, automatic full refresh, page-turn animation, full redraw, reading background filter |
| Personalization | Bottom bar, widget settings, wallpaper and lock screen, gestures, floating button position, page margin |
| Library | See [Library](https://github.com/yunshuangxiao/embrith/wiki/Library-EN) |
| System | Device name, time zone, 24-hour clock, language, app management, shared folders, memory, advanced and compatibility, logs, check for updates, about |

### Other common customization

- Display size: layout, spacing and text scale together, for all apps.
- Fonts: put ttf / otf files into the Kindle fonts folder and choose them in settings; takes effect after restarting Embrith. The font must contain Chinese glyphs to show Chinese.
- Page margin: distance from page frames to the left, right and bottom screen edges; default 22 dp.
- Reading background filter: for selected apps, backgrounds lighter than the threshold are shown as plain white; a smaller threshold filters more. Start with the default.
- Partial refresh: by default a full flash every 6 page turns to clear ghosting; choose every 1 / 3 / 6 / 10 pages or never. For ghosting you can also refresh the full screen manually (two-finger tap).
- Daily goal: see [Reading statistics](https://github.com/yunshuangxiao/embrith/wiki/Reading-Stats-EN).
- Language: Chinese / English.

## Gestures and quick buttons

- Configurable gestures: single- and two-finger taps and swipes. Actions include refresh screen, invert, back, home, front light, color temperature, Wi-Fi toggle, open status bar, open settings, sleep, screenshot, previous page, next page, switch app, and more. Swipe gestures also offer "adjust front light / color temperature", usable for two-finger vertical swipes (left half, right half) and single-finger vertical swipes along the left or right edge.
- Settings > Personalization > Gestures can restore the defaults in one tap.
- Quick buttons: the two round buttons in the pull-down panel and the settings home widgets share the same set of actions; actions with a value can be given one, and switches show their current state.
- Control area of the pull-down panel: the left boxes are fixed (airplane mode, Wi-Fi, Bluetooth, invert); the middle has brightness and color temperature bars.

![Gestures](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/settings_gestures.png)
