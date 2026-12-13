<h1 align="center">Chaos Vray 6 For Revit - Architectural Rendering Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7c3aed?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Chaos Vray 6 For Revit - V-Ray rendering, real-time ray tracing, proxy scene assembly, light baking</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Chaos Vray 6 For Revit on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://rlong2002.github.io/chaos-vray-6-for-revit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds
​
* V-Ray rendering plugin for Revit that adds real-time ray tracing inside the modeling viewport.
* Day one: open a Revit project and press Render to see photoreal output from your model.
* After you press Render, V-Ray builds the scene and writes the finished image to your output folder.

## First 3 clicks

1. Open Revit, go to the V-Ray tab, and click **Render** in the V-Ray toolbar.
2. In the V-Ray Asset Editor, pick a preset from the **Lighting** rollout and click **Apply**.
3. Click **Start Interactive Rendering** in the V-Ray Frame Buffer to render live while you orbit the model.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New Revit project |
| Ctrl+S | Save current project |
| Ctrl+O | Open project |
| F5 | Start rendering |
| Shift+F5 | Stop rendering |
| F9 | Open V-Ray Frame Buffer |
| Ctrl+Shift+L | Open V-Ray Light Lister |
| Ctrl+Shift+P | Toggle V-Ray proxy display |
| Ctrl+Shift+B | Bake lights to scene |
| Ctrl+R | Open V-Ray Asset Editor |

## Next steps

* **Set up proxies** - Swap heavy furniture families for V-Ray proxies to keep the model light.
* **Tune light baking** - Adjust bake resolution and sample count for cleaner indirect lighting.
* **Save render presets** - Store a preset per project type so day-two renders start from your settings.

## FAQ

### Can I render while Revit is still syncing to the central model?
Yes. Interactive rendering runs in the V-Ray Frame Buffer independently, so model syncs do not interrupt an active session.

### Does V-Ray proxy assembly change my Revit families?
No. Proxies reference external files and leave the original Revit families untouched in the model.

### How do I move a baked light solution to another view?
Bake the solution, then load the stored light data from the V-Ray Asset Editor in the target view.

## Notes

Chaos V-Ray is a trademark of Chaos Group. Revit is a trademark of Autodesk. This page is an independent quick-start guide and is not affiliated with or endorsed by either vendor.

<!-- m:ecb40e360b -->
