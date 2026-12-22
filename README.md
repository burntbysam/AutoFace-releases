# AutoFace

AutoFace exports the flat pattern of every sheet metal part listed on your open
Autodesk Inventor drawings, each as its own DWG, filed in folders by run and
thickness.

This page holds the download and how to use it. Nothing else is published
here.

## Download

**[AutoFace.exe](https://github.com/burntbysam/AutoFace-releases/releases/download/windows-latest-build/AutoFace.exe)**
(Windows, one file). The [release page](https://github.com/burntbysam/AutoFace-releases/releases/tag/windows-latest-build)
lists its version, size and SHA-256.

There is nothing to install and no admin rights are needed. Put the file
anywhere and run it. It works with the Inventor already on the computer; it was
written for Inventor Professional 2025.

The first time, Windows shows "Windows protected your PC", because the file
is not code-signed. Click **More info**, then **Run anyway**.

## Exporting flats

1. Start Inventor and open the drawings (`.idw`) you want to process. Open
   parts, assemblies and presentations are ignored.
2. Run AutoFace, pick the output folder with **Choose...** (it is remembered)
   and press **Scan open drawings**.
3. Check the table before anything is written. There is one row for each item
   of each parts list, with its thickness, what will happen to it, and the file
   it will become. Click a column header to sort.
4. Tick what you want in the **Export** column. Every sheet part starts ticked.
   **Deselect all** clears them and **Select all sheet parts** brings them back.
5. Press **Export flat patterns**. The summary at the end shows the counts and
   everything that was flagged, and offers to save the log.

Check a known drawing against its parts before you trust a whole batch.

## What to know

- **Files are named from the drawing's name.** Item 1 on a drawing named
  `1234-01101-I` becomes `RUN 11\1875\1234-1101-1.dwg`.
- **Nothing is overwritten.** If the file is already there, the part is skipped
  and flagged. Move the old file first to export it again.
- **Your models are not saved.** A part with no flat pattern gets one for the
  export, and it is removed again without saving the part.
- **The parts list decides.** If the thickness in the description and the
  model's thickness disagree, the description is used and the row is flagged. A
  part whose description is not sheet is not exported.

## Updates

When AutoFace starts it checks this page for a newer version and offers
**Update now**. A download replaces the program only after its checksum
matches and it passes its own self-test; otherwise the program you have is
kept. The **Help** menu checks at any time, and **Help > About AutoFace** shows
the version and build.

## If something goes wrong

- Every run is logged in the folder `AutoFace Logs` in your user folder.
- Settings, the list of thicknesses among them, are in
  `%APPDATA%\AutoFace\config.json`.

## Third-party software

AutoFace.exe carries the open-source software below. The licence texts are in
the [licenses](licenses) folder.

- [Qt for Python (PySide6)](https://doc.qt.io/qtforpython/) and the Qt
  libraries, under the GNU Lesser General Public License v3 (LGPL-3.0). Their
  source is at <https://code.qt.io>.
- [Python](https://www.python.org) 3.11 (PSF licence, `Python.txt`), with the
  libraries its Windows build carries (OpenSSL, libffi, bzip2, zlib and
  others), each under its own licence, listed at
  <https://docs.python.org/3.11/license.html>.
- [pywin32](https://github.com/mhammond/pywin32), under the PSF licence and
  the licences listed on its page.

Autodesk and Inventor are trademarks of Autodesk, Inc. AutoFace is not made or
endorsed by Autodesk.
