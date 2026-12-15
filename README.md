<h1 align="center">Foundry Hiero 15 - CAD to Print Mesh Converter for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Foundry Hiero 15 - CAD mesh conversion, STL repair, 3D print prep, Windows mesh tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Foundry Hiero 15 on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Launch the Installer</h2>

<p align="center">
  <a href="https://red-de5ign9847.github.io/foundry-hiero-15/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added batch mesh export from the File menu so multiple part files can be converted to STL and 3MF in one pass.
* Fixed a repair failure on non-manifold shells where nested cavities were left unfilled after the stitch step.
* Improved tessellation speed for large STEP assemblies by roughly 30 percent on multi-core machines.
* Updated the bundled OpenCASCADE core to 7.8.1 and refreshed the 3MF writer for spec compliance.
* Removed the legacy DirectX 9 preview path; the viewport now runs only on the DirectX 11 renderer.
​
## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 15.4.2 | 2026-02-11 | Batch export, manifold repair fix, tessellation speedup |
| 15.4.1 | 2026-01-22 | STEP import fix, 3MF writer refresh, viewport stability |
| 15.4.0 | 2025-12-09 | Shell repair rewrite, hollowing controls, new preview renderer |
| 15.3.3 | 2025-10-28 | IGES tolerance fix, unit scaling correction, preset import |
| 15.3.2 | 2025-09-15 | Startup crash fix, licensing refresh, DPI scaling |

## Core features

* Converts STEP, IGES, SLDPRT, and native CAD parts into STL, 3MF, and OBJ mesh files.
* Repairs geometry errors including holes, flipped normals, self-intersections, and non-manifold edges.
* Detects and merges duplicate vertices and degenerate triangles before export.
* Provides wall thickness analysis and overhang highlighting in the preview viewport.
* Supports hollowing and drain hole placement for resin and FDM print preparation.
* Handles unit conversion between millimeter, inch, and meter source files.
* Exports build plates as separate parts with per-part transform metadata preserved.
* Runs repair and tessellation jobs in background workers without blocking the viewport.

## Migration from previous versions

Version 15 drops the DirectX 9 preview renderer and the old `.hproj` project format; projects saved in Hiero 14 open through an automatic conversion step and are written back as `.hiero15`. Mesh presets moved from the application folder to `%APPDATA%\Foundry\Hiero15\presets`, and the legacy "Quick Fix" toolbar action has been replaced by the Repair panel. Custom tessellation profiles created in version 14 must be re-exported after conversion.
​
Before upgrading, back up your preset and profile folders to a separate drive. Run the 15.4.2 installer over the existing installation, then open Tools > Import Settings and point it at the backed-up preset folder to restore custom profiles. Keep the version 14 installer available until your first repaired and exported part has been verified in your slicer.

## FAQ

### Can Hiero 15 repair meshes that were already exported to STL?

Yes. Open an STL directly, run the Repair panel, and Hiero rebuilds the shell before writing a corrected file. Repair quality is higher when the original CAD source is available.

### Does the batch export keep part names and transforms?

Yes. Each converted file keeps its source part name, and 3MF exports retain per-object transforms inside the build plate document.

### Why does my STEP file import with the wrong scale?

Most scale mismatches come from a source file declaring inches while the import dialog expects millimeters. Check the import units dropdown and re-import before running tessellation.

### Where are repair logs written?
​
Repair and tessellation logs are written to `%LOCALAPPDATA%\Foundry\Hiero15\logs` and can be attached to a support report from Help > Export Diagnostics.

## Notes

Foundry Hiero is a product of Foundry Software Group. STEP, IGES, STL, and 3MF are referenced for interoperability only; SOLIDWORKS is a trademark of Dassault Systemes. All other trademarks belong to their respective owners.

<!-- m:caef3c0119 -->
