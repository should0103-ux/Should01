# Open 3D Studio

A mobile-first browser 3D editor prototype for Android. Built with Three.js. No AI API key or MCP required: ChatGPT Free can generate JSON commands which the user pastes into the editor.

## Deploy
Enable GitHub Pages in Settings → Pages → Deploy from a branch → `main` / root. Then open the Pages URL on Android Chrome and use Add to Home Screen.

## Features
- Three.js viewport with orbit controls
- Add box, sphere, cylinder, cone and torus
- Select objects, edit position/scale, delete
- JSON command bridge: `add`, `set`, `transform`, `delete`, `clear`, `light`, `camera`
- Import/export scene JSON and export GLB
- Responsive mobile layout

## ChatGPT Free workflow
Ask ChatGPT: “Return Open 3D Studio JSON commands to create [model]. Output one JSON object with a `commands` array. Use only add/set/transform/delete/clear/light/camera.” Paste the result into the AI Command Bridge and press Run Commands.

## Limits
This is an early prototype, not Blender parity. It currently focuses on procedural primitive-based scene construction; sculpting, vertex/edge/face editing, UVs, rigging, physics and a full offline renderer are future milestones. Three.js is loaded from jsDelivr, so the first load needs internet.

## Blender source
The official Blender source is public at https://github.com/blender/blender (official mirror). It is a very large C/C++ project with dependencies and build requirements; this web editor is an independent lightweight application, not a compiled Blender fork. Blender is GPL-3.0; review its license before redistributing modified Blender code.