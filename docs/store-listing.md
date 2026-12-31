# Godot Asset Store Listing (store.godotengine.org)

Paste-ready field values for the AniMate:2D plugin listing.
Prepared 2026-12-29; smoke-tested on Godot 4.6.3 and 4.8 stable.

## Identity

- Publisher: `htdevs` (slug `htdevs`)
- Asset name: `AniMate:2D Rig Importer and Runtime`
- URL slug: `animate2d-rig-importer`
- Asset type: Addon
- License: MIT
- Source code: https://github.com/haydentaylor-devs-prog/animate2d-godot

## Summary

Import and play .rig skeletal animations authored in AniMate:2D. Bones, two-bone IK, bezier easing, animation events, auto-bound sprites. Pure GDScript.

## Description

AniMate:2D is a 2D skeletal animation studio for iPad and Windows. This addon is its free Godot 4 runtime: import the .rig files the app exports and play them back with a dedicated node, with no re-rigging and no manual keyframe work in Godot.

What you get:
- An import plugin that turns .rig and .animrig files into AniRigResource assets.
- AniAnimationPlayer2D, a drop-in Node2D that plays rig animations with shortest-arc rotation and bezier easing.
- Two-bone IK solved at runtime, matching the authoring app's behavior.
- Auto-binding of sprite textures from the exported sprite pack folder.
- animation_event(name, payload) signals for frame events such as footsteps, hit frames, and spawns.
- Shaded part rendering (material masks and baked normal maps) via an included shader.
- Cloth and hair simulation on flagged bones.
- A playground scene for testing rigs without writing any code.

Pure GDScript, no GDExtension, nothing to compile. MIT licensed. The .rig format is fully documented, and the importer is exercised by an automated test suite in a consuming game project.

Get the authoring app: https://animate.htdevs.net

## AI usage disclosure (mandatory field)

Portions of this addon's GDScript were written with the assistance of an AI coding assistant (Anthropic's Claude), working under human direction. All code is human-reviewed and exercised by an automated test suite of 500+ checks in a consuming game project.

## Tags

Nearest available to: 2d, animation, skeletal, skeleton, sprite, importer, tools

## Media

- Thumbnail: `H:\AndroidStudio_Projects\store_assets\thumbnail_candidate_*.png` (pick one) or the app icon `animanager\assets\icons\app_icon_1024.png`
- Screenshots: GIFs from `docs/media/` (hero, shaded_mode, cloth_sim, events_effects, bone_aim); PNG stills in `store_assets\` as fallback if GIFs are rejected
- YouTube: add the 60-second round-trip video when it exists

## Version 1.0.0

- Archive: build with `git archive -o animate2d-godot-1.0.0.zip HEAD` (export-ignore strips everything but `addons/`)
- Minimum Godot version: 4.6 (leave maximum blank)
- Changelog:

First public release. Importer for .rig and .animrig files, AniAnimationPlayer2D runtime node, two-bone IK, bezier easing, animation events, sprite pack auto-binding, shaded part rendering, cloth simulation, and a playground test scene.

## Donation link

Single URL field: https://animate.htdevs.net/donate
(site support page listing both Patreon and Ko-fi; added 2026-12-29)
