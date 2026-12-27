# Colony Tracer

A single-file browser tool for tracing fungal colonies on plate photos and measuring their growth over time. Photos are read locally in the browser and are not uploaded.

## Which file to use

- `generic.html` (G1.1): for any photo set. A Names box shows how each file name is read (condition, plate, date), and you can change the pattern.
- `index.html` (v1.18): the original, written around one project's folder and file names.

## Use

1. Download the file and open it in a desktop browser.
2. Choose **Scale by** (reference line or plate rim) and enter the known length in mm.
3. Click **Load photo folder** and pick the folder of photos.
4. Set the scale, trace each colony, then press Enter to close the outline.
5. Click **Export CSV** for the measurements, and **Backup** at the end of each session.

Progress is saved in the browser for that file, so keep using the same copy.

## Features

- Click-point or freehand tracing, with editable outlines
- Area, perimeter, equivalent diameter, Feret diameters, circularity and solidity
- Radius towards and away from an opposing colony, and PIRG against control plates
- Photo alignment from landmarks, plus time-lapse strips and GIFs
- Blind mode and a repeat set for checking tracing reliability
- Table, growth graph and box plot views
- ImageJ/Fiji macro export for cross-checking measurements

## Earlier versions

Each saved version is its own commit, named in the commit history: v1.1 to v1.18 for `index.html` (v1.3 and v1.4 were not kept), and G1.0 and G1.1 for `generic.html`. Commit dates are the dates the files were last saved.
