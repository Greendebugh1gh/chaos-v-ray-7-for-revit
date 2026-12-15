<h1 align="center">Chaos V Ray 7 For Revit - Photorealistic Rendering Integration on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Chaos V Ray 7 For Revit - V-Ray rendering, Revit integration, GPU rendering, frame buffer compositing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos V Ray 7 For Revit on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Setup and Launch</h2>

<p align="center">
  <a href="https://greendebugh1gh.github.io/chaos-v-ray-7-for-revit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added V-Ray Frame Buffer light mix controls directly inside the Revit ribbon, so exposure and light balance can be adjusted without leaving the project.
* Improved GPU denoising speed on large interior scenes by roughly 18 percent in tests with 4K output.
* Fixed a crash that occurred when batch rendering views that referenced linked Revit models with missing material libraries.
* Updated the bundled V-Ray material converter to translate Autodesk Appearance assets introduced in the 2025 Revit release.
* Removed the legacy CPU-only draft renderer preset from the Render Settings dialog.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 7.2.1 | 2025-06-18 | Light mix in ribbon, GPU denoiser speedup, linked model fix |
| 7.2.0 | 2025-04-02 | Material converter update, batch render queue changes, UI refresh |
| 7.1.3 | 2025-01-27 | Frame buffer history fix, proxy export stability, licensing refresh |
| 7.1.0 | 2024-10-09 | GPU device selection, viewport preview updates, denoiser improvements |
| 7.0.2 | 2024-07-15 | Initial V-Ray 7 engine, new material library, sun and sky update |

## Core features

* Renders Revit camera, perspective, and section views with the V-Ray engine on CPU or GPU.
* Provides V-Ray material types in the Revit Material Browser alongside standard Autodesk materials.
* Includes the V-Ray Frame Buffer for color corrections, light mixing, and render history comparison.
* Supports proxy export of Revit families and linked geometry for heavy scene handling.
* Offers interactive viewport preview tied to the active Revit 3D view.
* Includes sun, sky, and artificial light settings that follow Revit lighting fixtures.
* Batch renders selected views and sheets to common image formats from a single dialog.

## Migration from previous versions

Version 7 changes the location of render settings: per-view settings now live in the Revit project under Manage, Rendering, instead of the separate Chaos settings file. Material definitions created with the V-Ray 6 material editor are converted on first open, and the old light cache files are no longer read. Draft renderer presets from version 6 are removed and need to be recreated.
​
Before upgrading, open each active project in the old version and run Export Settings from the Chaos ribbon to write a backup of material and light settings to a folder outside the Revit project directory. Install version 7, then use Import Settings in the same ribbon menu to bring materials and light values across. Keep the exported backup until the first full render completes successfully.

## FAQ
​
### Does version 7 open projects saved in Revit 2022?
Yes. Projects from Revit 2022 and later open normally, and V-Ray settings are created per view on first render.

### Can I render with more than one GPU?
Yes. Open Render Settings, GPU Devices, and select every card you want to use. Cards can be enabled or disabled per session.

### Where are V-Ray materials stored?
They are saved inside the Revit project file. Shared material libraries are stored in the Chaos assets folder under ProgramData on Windows.

### How do I move render settings between projects?
Use Export Settings and Import Settings in the Chaos ribbon. The exported file carries materials, light values, and per-view render options.

## Notes

Chaos, V-Ray, and Revit are trademarks of their respective owners. Chaos V-Ray 7 for Revit is a rendering integration for Autodesk Revit on Windows and is not affiliated with or endorsed by Autodesk. Product names are used for identification only.

<!-- m:581ad42bc3 -->
