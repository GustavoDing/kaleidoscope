<h1 align="center">Kaleidoscope - Color Palette and Theme Manager on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Kaleidoscope - color palette manager, theme preview, CSS export, ASE export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Kaleidoscope on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://gustavoding.github.io/kaleidoscope/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Kaleidoscope

Kaleidoscope is a color palette and theme manager for Windows from Xelora Software. It extracts palettes from images and design files, previews them live as full interface themes, and exports to CSS, JSON, and Adobe ASE.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11, latest update |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU | DirectX 11 capable | DirectX 12 capable, 2 GB VRAM |
| Storage | 200 MB free | 1 GB free (palette libraries and image sources) |
| Image import | PNG, JPEG, BMP | PNG, JPEG, TIFF, WebP for extraction |

## Recipes

### Recipe 1: Extract a palette from a screenshot

Turn a screenshot into an editable set of colors.
​
1. Open File > Import Image and select a PNG or JPEG screenshot.
2. In the Extract dialog, set the color count to 5 or 8.
3. Use the eyedropper to add colors the extractor missed.
4. Click Save to Library and name the palette.
​
**Gotcha:** Antialiased text edges produce near-duplicate shades, so raise the merge threshold before saving.

### Recipe 2: Live-preview a palette as a Windows theme

See a palette applied to the app interface before committing.

1. Select the palette in the Library panel.
2. Click Preview Theme in the top toolbar.
3. Switch between Light and Dark preview modes.
4. Use the sliders to adjust accent saturation, then click Apply.

**Gotcha:** Preview mode does not touch system colors; only Apply writes the Windows theme file.

### Recipe 3: Export a palette to CSS

Produce ready-to-paste CSS variables for a web project.

1. Right-click the palette and choose Export > CSS.
2. Pick Custom Properties or SCSS Variables under Output Format.
3. Choose the hex, rgb, or hsl notation in the color model menu.
4. Set output to a single file or one file per palette, then click Export.

**Gotcha:** Export names with spaces are converted to hyphens, so set variable names before copying.

### Recipe 4: Ship a palette to design tools as ASE

Hand colors to designers in a format Illustrator and Photoshop read.

1. Open File > Export > ASE.
2. Check the colors to include; uncheck any you want to keep private.
3. Enter a group name for the swatch set.
4. Save the `.ase` file and open it in the design tool's Swatches panel.

**Gotcha:** ASE permits a maximum of 8 characters per swatch name, and longer labels are truncated silently.

### Recipe 5: Build a palette library from a folder of images

Batch-extract palettes instead of importing one image at a time.

1. Go to Tools > Batch Extract.
2. Add a folder and select the image types to include.
3. Set a fixed color count and a naming pattern such as `{file}-palette`.
4. Click Start, then review results and click Add All to Library.

**Gotcha:** Batch extraction runs sequentially on large folders, so cap the count to keep a hundred-image run short.

### Recipe 6: Undo a bad automatic theme

Restore your previous theme after an automatic palette selection.

1. Open the History panel on the right side.
2. Locate the automatic theme entry by timestamp.
3. Click Restore next to the prior entry.
4. Confirm to rewrite the Windows theme, then delete the unwanted entry.

**Gotcha:** History keeps the last 30 theme changes, so restore the previous theme promptly after a bad apply.

## FAQ

### Does Kaleidoscope read palettes from Photoshop or Illustrator files?

Not directly. Save the Adobe swatches as ASE from the design tool, then open the `.ase` file with File > Import > ASE.

### Can I edit a palette after extraction?

Yes. Open the palette in the Library, then use the color editor to change any swatch, add colors, or remove duplicates. Edits save when you close the palette.

### Where does Kaleidoscope store palettes and exports?

Palettes live in the library folder under `%APPDATA%\Xelora\Kaleidoscope`, and export output goes wherever you point the Export dialog.

### Does exporting change a palette's colors?

No. Export is read-only. Colors are converted only in the written file, and the library copy stays exactly as edited.

## Notes

Windows is a trademark of Microsoft Corporation. Adobe, Illustrator, and Photoshop are trademarks of Adobe Inc. Kaleidoscope is a product of Xelora Software, and this page is not affiliated with Microsoft or Adobe.

<!-- m:c90de3b87c -->
