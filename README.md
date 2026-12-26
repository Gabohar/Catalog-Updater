# Catalog Updater

Manual discography comparison panel script for **foobar2000** (JScript Panel 3).  
Originally conceived around an automatic release-radar workflow, **Catalog Updater** is now a **manual, on-demand search tool** that compares an artist's remote album catalog against your local foobar2000 library and displays the results in a dedicated popup window.

**Author:** Gabohar  
**Version:** 1.0.0

## Key Features

- **Manual Artist Search:** Type an artist name directly in the panel, press `Enter` or click **Search** (supports `Ctrl+V` paste and clears the input on submit).
- **Local Library Diff:** Matches owned albums using `$if2(%album artist%,%artist%)` and simplified title keys to list missing releases sorted newest-first.
- **MusicBrainz + iTunes Fallback:** Queries MusicBrainz first (with retry handling on transient `429`/`500`/`503` errors) and falls back to the iTunes Search API when needed.
- **Release Categories:** Tags albums as `[Studio]`, `[Live]`, or `[Compilation]` while filtering out singles, EPs, and excluded release types.
- **Scripted Alphabet Support:** Preserves Latin, Cyrillic (`\u0400-\u052F`), Kana, and Kanji characters during title normalization.
- **Popup Results Window:** Launches a WinForms popup window (via PowerShell) with live progress, native scrollbars, **Copy Report**, **Color...**, and **Close** controls.
- **Dark Theme & Color Picker:** Persists background color in panel properties (`CU_BG_COLOR`), includes quick presets, and opens the native Windows color dialog.
- **Context Menu & History:** Retry the last artist, reopen the popup window, jump to recent searches, copy the formatted report, or clear results.

## Configuration (`CONFIG`)

- `itunesCountry`: Storefront filter for the iTunes fallback (empty `""` for global search, or e.g. `"JP"`).
- `mbMinScore`: Minimum MusicBrainz artist match score (default `75`).
- `showOwned`: Include owned albums in the clipboard report (`false` by default).
- `maxHistory`: Number of recent artists kept in the right-click menu (default `6`).
- `popupTopMost`: Keep the results popup above other windows (`true` by default).

## Requirements

- **foobar2000** with **JScript Panel 3**.
- Windows PowerShell with ActiveX (`WScript.Shell`, `Scripting.FileSystemObject`, `ADODB.Stream`) enabled for HTTP requests and the popup window.
