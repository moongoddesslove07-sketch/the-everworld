# Everworld — Photorealistic Visual Standard

## Locked creative direction
- Photorealistic environments and human characters.
- Both visitor-controlled avatars and autonomous background residents/workers.
- One connected city, not disconnected rooms or block-built placeholder buildings.
- Empress Light luxury identity: champagne-gold details, deep emerald accents, warm natural lighting, refined modern architecture.

## Destination map
1. Arrival Plaza — central arrival and orientation.
2. Empress Lounge — social lounge, gathering and community events.
3. Healing Gardens — outdoor reflection and restorative experiences.
4. Wellness Sanctuary / Spa — reception, treatment suites, hydrotherapy, relaxation and wellness spaces.
5. Style Studio — fashion boutique, styling suites, dressing rooms and runway/showcase.
6. Dating District — social discovery and connection spaces.
7. Host Mode — the seventh experience layer for the host/TikTok LIVE broadcast; it is not a seventh physical building.

## Quality gate — no block substitutes
- Architecture, furniture, vehicles, props and people must be sourced as high-quality, properly licensed 3D assets or custom-made models.
- Preferred formats: GLB/GLTF with PBR materials and embedded or correctly referenced textures.
- Human characters must have believable anatomy, skin/hair/clothing materials, facial detail and rigged animation. No capsule/sphere people in production scenes.
- Buildings must have complete facades, entrances, windows, interiors and collision meshes where appropriate.
- Materials should use physically based roughness/metalness maps; glass must have appropriate transparency/reflection.
- Use an HDR environment, image-based lighting, contact shadows and tone mapping.
- Optimize meshes and textures for browser performance and TikTok LIVE capture; provide LODs and compressed textures where possible.

## Current prototype
- `index.html` remains the current landing/world prototype.
- `world-test.html` remains the earlier Babylon.js blockout. Do not treat its primitive buildings/avatars as the visual target.
- `photoreal-test.html` is the new asset-ready Babylon.js test stage. It intentionally does not fake missing models with cubes. It reports pending GLB files.
- Add licensed/custom models under `assets/models/` using the filenames in `assets/models/README.md`.

## First acceptance test
The first destination is the Arrival Plaza. It passes only when a visitor can view a convincing, fully modeled environment with real architectural assets, natural lighting, detailed materials, and at least two realistic animated background humans plus a controllable visitor avatar. Only after that quality gate passes should the same standard be applied to the other districts.
