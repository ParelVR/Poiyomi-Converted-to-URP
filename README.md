# Poiyomi Converted to URP

Poiyomi Toon 10.0.31 running in Unity's Universal Render Pipeline. Poiyomi Toon is made by Poiyomi; its own licence files ship inside the package.

Built and tested in Unity 6000.4.11f1, URP with Forward+.

## Files
- `Poi.Toon.10.0.31.unitypackage`: the original Poiyomi Toon 10.0.31 (GitHub release v10.0.31).
  sha256 `86d7f9075fde58320540410108c25dd83db497dbefdef3200d95331ce6be16c7`
- `PoiyomiURP_Addon_10.0.31.unitypackage`: the URP add-on (23 files, fixed 2026-11-28: the PoiURP menu now shows in a fresh project).
  sha256 `701d9ed51b9137c4d9c0ccef43336ad3229cc61e51c0ccb3205c68b3b22f71e7`

## Download
Get both packages from the [Releases page](https://github.com/ParelVR/Poiyomi-Converted-to-URP/releases/latest), or with the green Code > Download ZIP button.

## Install
1. Open a URP project.
2. Import `Poi.Toon.10.0.31.unitypackage`.
3. Import `PoiyomiURP_Addon_10.0.31.unitypackage` and let it overwrite the files it replaces.
4. Run **PoiURP > Set Up URP For Poiyomi**.
5. If you have Built-in Poiyomi materials, select them or their folders, then run
   **PoiURP > Convert Poiyomi Materials To URP**. With nothing selected, it converts every material in the project.

## What the add-on adds
- **New URP shaders**, built from Poiyomi's own URP modules:
  - `.poiyomi/Poiyomi Toon URP Two Pass`
  - `.poiyomi/Poiyomi Toon URP Outline Early`
  - `.poiyomi/Poiyomi Toon URP + Lil Fur Two Pass`
- **Reflection fix for every URP shader.** Under Forward+, unlocked materials thought the scene had no
  reflections and used the fallback cubemap. That broke metal, clear coat, stylized reflections and env rim.
  The helper now also checks URP's `_GlossyEnvironmentCubeMap`.
- **Fake Shadow** now has a URP SubShader. Before, it drew nothing in URP.
- **PoiURP menu:**
  - *Set Up URP For Poiyomi* turns on the opaque and depth textures, which Grab Pass and the depth effects
    need. It also adds two Render Objects features that draw the `PoiOutline` pass. Outlines set to
    "Render Feature (URP)" use them.
  - *Convert Poiyomi Materials To URP* moves each Built-in material to its URP twin. Locked materials are
    unlocked, switched and locked again. Old 9.3 materials go to the 10.0 URP twin. Values, keywords, render
    queue and RenderType are kept.
  - *Generate URP Shaders* rebuilds every URP shader. Run it after you edit Poiyomi modules.

## Tested
- 66 render cases, each one URP unlocked, URP locked and Built-in. Locked and unlocked matched in all 66,
  with no compile errors and no pink materials.
- These match Built-in: every feature module, every lighting mode, all three outline types, fur (plain,
  transparent, two pass), Two Pass, Grab Pass, World, cutout and the transparent modes.
- The converter was run on 18 Built-in materials, half of them locked. Each one landed on the right URP
  shader and rendered the same as a material made in URP.

## Known differences (from the pipelines, not the port)
- **Light tint.** Built-in hands lights to shaders differently, so the same scene looks bluer and salmon in
  Built-in and greyer and pinker in URP.
- **Extra lights.** Built-in draws point and spot lights in a separate additive pass. URP lights everything in
  one pass. As a result:
  - The Post Processing hue shift and contrast reach every light in URP. In Built-in they skip the extra
    lights.
  - A white Fade material lit past 1.0 turns flat white in URP. In Built-in each light is clamped on its own,
    so the colour survives. Grey Fade materials look the same in both.
