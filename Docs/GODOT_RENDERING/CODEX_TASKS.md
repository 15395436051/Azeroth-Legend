# Codex 开发任务 — Godot 渲染测试与画质系统

> 执行约定：先审计仓库，再小步实现；不要覆盖已有 UE5.5 文件或修改 AzerothCore 服务端。

## 全局约束

- Repository: Azeroth-Legend
- Engine: Godot 4.x Stable（先记录具体版本）
- Renderer: Forward+
- Graphics API: Vulkan 优先
- Main test GPUs: NVIDIA RTX 3080 / RTX 4080
- Target: 1440p High, balanced image quality and performance
- Art direction: preserve Warcraft-classic visual identity; improve lighting and effects
- Language: GDScript first
- Documentation: Chinese explanation + English implementation instructions

## TASK RENDER-00 — Repository and environment audit

### Instructions
1. Inspect repository structure and existing project files.
2. Identify whether a Godot project already exists.
3. Record the exact installed Godot version if available; do not assume it.
4. Inspect .gitignore and ensure local proprietary assets are excluded.
5. Do not modify/delete UE5.5 files, AzerothCore server files, or original client assets.
6. Produce `Docs/GODOT_RENDERING/RENDER_ENVIRONMENT.md`.

### Acceptance
- Existing files and project layout are documented.
- No existing project files are overwritten.
- Proprietary asset paths are excluded from Git.

## TASK RENDER-01 — Create a standalone render test scene

### Instructions
1. Create or extend the standalone Godot project only after auditing the repository.
2. Create `scenes/test/RenderTest.tscn`.
3. Add WorldEnvironment, Sky, DirectionalLight3D, Camera3D and a small test geometry set.
4. Include representative materials: painted stylized surface, metal, leather-like surface, stone, wood and foliage.
5. Add clear toggles for shadows, SSAO, SSR, fog and glow.
6. Keep the scene independent of WoW proprietary assets until asset permissions and formats are verified.

### Acceptance
- The scene opens and runs in the selected Godot version.
- Each effect can be enabled/disabled independently.
- A short setup and run guide is provided.

## TASK RENDER-02 — Implement quality presets

### Required files
- `scripts/graphics/graphics_quality_manager.gd`
- `scripts/graphics/graphics_settings.gd`
- `resources/graphics/quality_presets.tres` (or an equivalent data-driven format)

### Instructions
1. Implement Medium, High and Ultra presets.
2. Centralize all quality settings; avoid scattered hard-coded values.
3. Expose shadow quality, SSAO, SSR, fog, glow, render scale, particle density, view distance and animation update budget.
4. Save and load user preferences using Godot's user data directory.
5. Keep renderer selection separate from runtime quality presets.
6. Add safe fallbacks if a setting is unsupported by the selected renderer.
7. Do not change renderer at runtime.

### Acceptance
- Switching presets updates the intended settings.
- User preferences persist across restarts.
- Invalid or missing settings fall back safely.

## TASK RENDER-03 — Add MMORPG scalability controls

### Instructions
1. Implement distance-based visual tiers for remote characters and NPCs.
2. Reduce non-critical animation update frequency at distance.
3. Add particle budgets and distance-based effect reduction.
4. Limit real-time shadow casting to important lights.
5. Add hooks for LOD, occlusion culling and map streaming.
6. Do not invent final distance thresholds; make them configurable and validate them in test scenes.

### Acceptance
- The test scene can simulate multiple character/effect loads.
- Scalability settings are configurable and documented.
- Important combat readability is preserved when effects are reduced.

## TASK RENDER-04 — Profiling and report

### Instructions
Run or prepare repeatable tests for:
- 1 / 20 / 50 / 100 characters
- Idle / locomotion / combat animation
- Multiple particle systems
- Multiple dynamic lights
- 1080p / 1440p / 4K where hardware permits

Record:
- Average FPS and 1% low
- CPU frame time and GPU frame time
- RAM and VRAM usage where measurable
- Draw calls, visible objects and active particles
- Godot version, GPU, driver, resolution and preset

### Acceptance
- Produce `Docs/GODOT_RENDERING/PERFORMANCE_REPORT.md`.
- Clearly label untested measurements as TBD.
- Do not claim a target is achieved without a captured test result.

## TASK RENDER-05 — Visual direction capture

### Instructions
1. Capture screenshots from the actual Godot RenderTest scene.
2. Save approved screenshots under `Docs/GODOT_RENDERING/screenshots/`.
3. Add a short caption describing the scene, preset, resolution and engine version.
4. Never label concept art or web reference images as in-game screenshots.
5. Do not commit proprietary WoW assets or unlicensed third-party assets.

### Acceptance
- Screenshots are genuine captures of the project build.
- Each image has reproducible test metadata.
