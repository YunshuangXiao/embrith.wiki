# Library

[简体中文](https://github.com/yunshuangxiao/embrith/wiki/Library) | **English**

The library is a separate page in the bottom bar with its own reader. Inside the library, swipe left or right to switch between "Recent" and "Library".

![Library](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/library_folders.png)

## Supported formats

| Kind | Formats |
|---|---|
| Text books | txt, epub, mobi, azw, azw3, kfx (no DRM) |
| Comics | cbz, cbt, and epub / mobi / azw3 made of image pages |
| Listed only, cannot be read | cbr, cb7 (convert to cbz first) |
| Not supported | pdf |

## Add book folders

1. If the books are on Kindle storage, first share the folder read-only to Android in Settings > System > Shared folders. Sharing takes effect after restarting Embrith; the path inside Android is /data/media/0/Kindle/ plus its location on the Kindle.
2. With no folders chosen, the library shows the big "+" page; tap "Add folder" (or Settings > Library > Library folders).
3. Enter a folder and tap "Choose this folder". Several can be chosen; once a parent folder is chosen, its subfolders need no separate selection. The whole storage cannot be chosen.
4. After that the library home shows only the chosen folders. .sdr files are hidden in every chosen location.

Tip: shared folders can be read by any Android app with storage permission, so do not share private files; the system and embrith folders cannot be shared.

## Browsing

- Settings > Library > Library location (page layout): List (default) or Grid, applied separately to the library and the recent list.
- Grid: covers are always 3:4. Set the number per row (2 to 5) and rows per screen (2 to 5, or automatic; with automatic, scroll vertically beyond one screen). Folder covers show the folder name. For books without a cover choose to show the title, title and author, title and format, or nothing. Covers are generated the first time the grid is shown, which is slower.
- List: "After the title in the list show" sets the small text on the right of each book (Format and size (default), Format only, None); "Recent page shows the folder" only affects list mode.
- Book names: file name (default) / title / title - author / author - title. Title and author come from the book itself and are read in the background the first time; if missing, the file name is shown.
- Recent: set how many rows of covers the reading page shows.
- Tap a book to open it. With Settings > Library > Ask before opening on, tapping a book asks for confirmation first, to avoid accidental taps.
- Top bar: logo on the left; refresh, display mode switch and settings on the right.

![Library settings](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/settings_library.png)

## Sorting and grouping

- Sort by: Name, Natural (2 before 10), Pinyin, Modified, File size, Type, Recent (never-read last); plus "Reverse order" and "Folders first".
- Grouping: splits books into virtual folders by a condition; you only see the books after tapping in. Conditions: Author, Series, Format, Initial, Tag. Books without the information go to "Unknown author / No series / No tag". Series exist only for epub.
- "Group books in a folder" controls whether grouping applies inside a folder.
- Long-press the sort or grouping button in the top bar to pop up the options quickly.
- "Show hidden files (folders)" can be turned on separately.

![Sorting](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/library_folder_tools.png)

## Book properties

Long-press a book or folder to see details and "Edit properties": tags (comma separated), series, series number and so on. Changes can be reverted.

## Chapters

- epub: split by the table of contents (including anchors within one file); when the table is insufficient, chapters are detected from heading lines in the text.
- txt: chapter headings are detected automatically (Chinese chapter words, English chapter / part, numbered lines, layout).
- Custom regex: Settings > Library > Chapter regex. Any line in the book (leading and trailing whitespace removed) that matches counts as a chapter heading; if nothing matches or fewer than two chapters result, automatic detection is used. Reopen the book after changing it. Example for Chinese headings:

```
^\s*第[0-9一二三四五六七八九十零〇百千两]+[章回节卷集部篇].{0,30}$
```

## Reading

- The reading page shows "Now reading" and the recent books; tap a cover to continue.
- Leading spaces at paragraph start do not add up; the first-line indent from settings is applied uniformly.
- Page turning: gestures can be set to "previous page / next page" ❓ (the reader's own page-turn behavior was not checked for this page).

## Maintenance

- Clear recent list: clears only the list; reading position and bookmarks are untouched.
- Clear cover cache: covers are regenerated the next time the grid is shown.
- The position of floating tools can be dragged in Settings > Personalization > Floating button position.

## Limits

- kfx supports only DRM-free text books (such as Send to Kindle); image-type kfx (comics) is not supported.
- The library reads Kindle storage, so no data is available while MTP is connected.
