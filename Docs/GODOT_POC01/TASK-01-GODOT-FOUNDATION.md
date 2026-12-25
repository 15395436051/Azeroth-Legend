# TASK-01 — Godot Foundation / 创建客户端基础工程

## 中文操作说明

先完成 TASK-00 并阅读仓库审计报告。安装 Godot 4.x Stable（Standard 版本即可）。记录实际 Godot 版本，团队后续统一使用该版本。

Codex 工作目录必须是仓库根目录。若目标目录已存在，先检查内容并兼容，不得覆盖已有工程。

## Codex Prompt (English)

Task: Create the Azeroth-Legend Godot client foundation.

Target directory: ClientGodot/
Engine: installed Godot 4.x Stable
Language: GDScript

Before editing:
- Read Docs/GODOT_POC01/REPOSITORY_AUDIT.md if it exists.
- Inspect existing files and avoid overwriting user work.
- Do not modify the original client directory, UE5.5 files, or AzerothCore server.

Implement a minimal runnable 3D project:
1. Create or safely initialize project.godot.
2. Configure scenes/main/Main.tscn as the main scene.
3. Add a simple test environment with ground, directional light and a clearly visible placeholder capsule.
4. Create scenes/characters/HumanWarrior.tscn using CharacterBody3D.
5. Implement reusable WASD movement and gravity.
6. Add a third-person camera using SpringArm3D and Camera3D.
7. Implement mouse camera rotation and bounded zoom.
8. Separate movement, camera and animation-controller responsibilities.
9. Define input actions: move_forward, move_backward, move_left, move_right, jump, camera_rotate, camera_zoom_in, camera_zoom_out.
10. Add a placeholder AnimationTree/AnimationPlayer integration point, but do not invent or hardcode nonexistent animation resources.

Suggested scripts:
- scripts/character/player_controller.gd
- scripts/character/animation_controller.gd
- scripts/camera/third_person_camera.gd

Create Docs/GODOT_POC01/GODOT_ARCHITECTURE.md explaining:
- Scene hierarchy
- Input map
- Script responsibilities
- How to run the project
- Tested Godot version

Validation:
- Run Godot headless editor/import validation if the executable is available.
- Fix parse errors and missing-resource errors.
- Do not claim the project was tested if Godot is unavailable.
- Report exact commands and results.

Do not add networking, AzerothCore protocol code, maps, monsters, inventory or combat systems in this task.
