# Blokab

**A LabPBR workshop for Minecraft textures.**

Blokab helps you make normal maps (`_n.png`) and specular maps (`_s.png`) by hand, pixel by pixel, with a live 3D preview of your block. It handles the technical side of LabPBR. The look is up to you: nothing is generated for you.

## What you can do

**Depth and normal map**
- Dig, raise and smooth the surface with a brush
- Draw straight lines, one by one or linked together
- Paint normal map colors directly: pick an angle on a color ball, or take one with the eyedropper
- Paint angles that follow the way you move the mouse
- Smooth along the height, so the light follows your relief
- Snap to whole pixels, or to 1/2, 1/3 or 1/4 of a pixel
- Bevel edges with a slope, a rounded profile or steps, in up to 16 directions
- Push or pull a selection right on the 3D block
- Draw stairs and tilted bands

**Specular**
- Set shininess, reflection, porosity, subsurface and glow with simple sliders
- Use the LabPBR metals: iron, gold, aluminum, chrome, copper, lead, platinum and silver
- Start from ready-made materials (stone, wood, glass, metal...) and save your own presets
- Add puddles of water

**Working with packs**
- Open a whole resource pack folder and browse its blocks in 3D
- Edit blocks with several faces, doors, beds, block states and animated textures
- Switch between versions (colors, woods, copper stages) and states (lit, open...) while keeping your selection
- Copy and paste maps between blocks, then move, rotate or flip the piece
- Copy your relief to other versions of a block and to similar blocks
- See through stained glass, ice, slime and honey in the 3D preview
- Change the resolution: the color texture is saved at the same size and still looks the same
- Save straight into your pack, or export the images

**And also**
- Selection tools: rectangle, hollow rectangle, ellipse, lassos and magic wand
- Symmetry: left and right, top and bottom, or both
- Hold a button to see your block without your work
- Save a photo (with the sky or a transparent background) or a turning video of your block
- Preview with sun, torch and rain, and choose the ground that shiny blocks reflect
- Textures from 8× to 512×
- English and French
- Hover any setting for 3 seconds to see what it does

## Download

Get the latest installer from the [Releases](https://github.com/deadoo16/blokab/releases) page.

- Windows, 64-bit
- The app is not signed, so Windows may show a warning. Click **More info**, then **Run anyway**.

## Using your textures in the game

You need a shader pack that supports LabPBR. In the shader settings, turn on the LabPBR or "resource pack" material option. The 3D preview was tuned by comparing it with BSL Shaders, so other shaders may look a little different.

## Files

- `_n.png` and `_s.png`: the images Minecraft shaders read
- `.blokab`: your project, presets or backup, to reopen later or share

## Privacy

Your textures stay on your computer. At startup, the app asks GitHub if a new version is out. You can turn this off in **Help**.

## Found a bug?

In the app, open **Help > Report a bug**. You can also [open an issue](https://github.com/deadoo16/blokab/issues) here. A screenshot helps a lot.

## Credits

Built with [Electron](https://www.electronjs.org/) and [Three.js](https://threejs.org/). LabPBR is a community standard, described on the [shaderLABS wiki](https://shaderlabs.org/wiki/LabPBR_Material_Standard).

Blokab is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
