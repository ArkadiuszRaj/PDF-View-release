<p align="center">
  <img src="pdf-viewer.svg" width="112" alt="PDF View">
</p>

<h1 align="center">PDF View</h1>

<p align="center">PDF files: pages, bookmarks, layers, text search, measuring and markup saved into the PDF</p>

A PDF viewer with measuring and markup: the pages, bookmarks, thumbnails and layers of a PDF,
text search across the pages, distances, areas and points, and markup as in a PDF editor,
saved onto the file's own pages (or as a vector PDF of the current view). React + TypeScript
in the browser, a small Node.js server (fastify) on localhost, packaged as a `.deb`, an
AppImage, a Windows installer and zip and a macOS tar.gz, each with a bundled Node.js, as the
other viewers of Start View.

It was the PDF part of CAD View (its history is kept here); CAD View is DWG and DXF now and
still saves a drawing as PDF.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/PDF-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `pdf-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu; "Open with" of `.pdf`. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `pdf-viewer-<version>-win64.zip` | unzip anywhere, run `pdf-viewer.exe` |
| Debian, Ubuntu | `pdf-viewer_<version>_amd64.deb` | `sudo apt install ./pdf-viewer_<version>_amd64.deb`; the menu entry, `pdf-viewer` on the command line |
| any Linux | `pdf-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `pdf-viewer-<version>-macos-arm64.zip` | PDF View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The manual as PDF:
[PDF-View-manual.pdf](https://github.com/ArkadiuszRaj/PDF-View-release/releases/latest/download/PDF-View-manual.pdf),
[PDF-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/PDF-View-release/releases/latest/download/PDF-View-podrecznik.pdf).

## Updates

PDF View looks for a newer release by itself and offers it at the bottom right: **Upgrade** fetches it, checks it against the SHA-256 of the release and installs it, **Start the new version** opens the same files in it. **Later** and **Skip this version** keep it as it is. The server fetches it, not the browser (it is not in the browser's downloads). On Windows the installer can replace the files only once the application is closed, so right after the fetch it closes (its other windows too, asked if open), runs `setup.exe /S` and opens the new version; its steps in `%LOCALAPPDATA%\pdf-viewer\pdf-viewer-upgrade.log`.

## Running it

```sh
pdf-viewer plan.pdf             # opens the browser on the PDF
pdf-viewer --app plan.pdf       # in a window of its own (Edge, Chrome, Chromium; else the browser)
pdf-viewer                      # opens the browser; files are opened from the page (or dropped on it)
pdf-viewer plan.pdf --no-open   # only the server: open the printed address yourself
```

## Using it

The window is laid out by the interface manifest of the family (2.1, `docs/manifest-interfejsu.md`
of View-Shell), as the other programs of Start View; the whole manual, with its pictures, is in
the **Help** panel (F1) and in docs/manual.md (Polish:
docs/podrecznik.md).

![The window of PDF View](img/window.png)

- **the menu bar**: the logo, **File** (open, open recent ▸, save as PDF or print, import /
  export of the markup, close), **Edit** (undo, redo, delete, select none, find), **View** (zoom,
  whole page, turn, previous / next page, black and white, the snapping grid ▸, panels ▸, theme
  ▸, language ▸, full screen), **Tools** (the tools of the palette, finish the measurement,
  colour ▸, width ▸), **Help** (the manual, the keyboard shortcuts, about), the name of the
  document (its full path in the tooltip). Every command is in a menu, its key next to it;
  in a narrow window the menus fold into ☰
- **the toolbar**: open, save as PDF or print · undo, redo · zoom in, zoom out, whole page, turn
  left / right · previous / next page; the lens (find) on the right; what does not fit goes to »
- **the tool row** under it: the options of the tool (the colours, the widths, delete, finish
  the measurement) and the find field (Ctrl+F) with its count and ‹ ›
- **the palette** at the left edge: the tools, an icon each, the key in the tooltip
- **the rail** at the right edge: **Notes** (the marks), **Pages** (the bookmarks, folded,
  or thumbnails of the pages), **View** (black and white, the snapping grid, the layers:
  the optional content of the PDF) and **Help** (the manual)
- **the status bar**: the page (a list to go to another), the sheets found, the cursor's
  coordinates, the last measurement
- **touch**: 44 px targets with a finger, the tooltip of a held finger, one finger the tool,
  two fingers pan and zoom, a double tap the double click; on an upright tablet the panel lies
  over the document

- the pages are sheets in millimetres, read as vectors (PDF.js): paths, text with its widths,
  images (a QR code, a scan), the layers of a CAD export; black is shown white on the dark
  screen, white fills and the page background are left out (the light theme shows it as on
  paper)
- wheel: zoom at the cursor; drag with the right (or the middle) button: pan; double click or
  F: the whole page; Q / E turn the view; the keys are in the menus and the tooltips (V select,
  H pan, Z zoom window, D distance, A area, I point, O origin, P pen, M highlighter, L line,
  X cross, W arrow, R rectangle, B filled rectangle, C cloud, T text; 1–6 the colours, [ ]
  the width, G the grid; Help › Keyboard shortcuts)
- **Find text** (Ctrl+F): all the pages; the bookmarks fold down to the chapters holding the
  text and the thumbnails to the pages holding it, with the number of hits; case and Polish
  characters ignored
- measuring: a distance, an area with its perimeter, a point with its coordinates, the
  origin they are given from (one per page); the points snap to the vertices of the page and
  to the grid; mm and m² of the paper (or at the scale of a sheet found on the page)
- markup: pen, highlighter, line and cross, arrow, rectangle, filled rectangle (covers what
  is under it), revision cloud and text, in six colours or any other and three widths;
  comments and done ticks in **Notes**; export / import as `.markup.json`. It is saved as you
  go next to the file (`plan.pdf.markup.json`), or, for a file opened from the page or in a
  folder that cannot be written, in the data folder under the content hash for uploads or the content and path hashes for read-only files
  (`~/.local/share/pdf-viewer/markup/`, Windows `%APPDATA%\pdf-viewer\markup\`); the file
  itself is never changed. The shown layers are kept the same way
- **Save as PDF or print…** (Ctrl+P): **the document's own pages** with the markup drawn over
  them where it was put, the pages unchanged (images, fonts and all; pdf-lib,
  `src/shared/pdfmarkup.ts`), turned as the view, the comments on a last page; or the current
  view, the whole page or the sheets re-drawn as a vector PDF on A4–A0 or at a scale (jsPDF,
  `src/client/pdf.ts`). **Print…** sends the same PDF to the print dialog of the browser

Not drawn (listed in the status bar): shadings; clipping is not applied, patterns are a grey
tint, the fill rule is even-odd.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (PDF.js is Apache-2.0, pdf-lib, fontkit and jsPDF MIT, DejaVu Sans
under the Bitstream Vera / DejaVu licence): its THIRD-PARTY-NOTICES.


The shared code of the window (`src/view-shell/shell/`) and of the update
(`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository)
and is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its `*.test.ts` run with `npm test`);
after a clone `git submodule update --init` (make does it). The interface manifest is there
too, `src/view-shell/docs/manifest-interfejsu.md`.
