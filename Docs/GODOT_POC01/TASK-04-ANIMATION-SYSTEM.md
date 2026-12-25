# TASK-04 — Godot Modern Animation System / 现代动作系统

## 前置条件

必须先完成 TASK-03，并且已经得到实际可用的 GLB 人物和经过检查的重定向动作。若动作资源尚未准备好，先创建接口和占位测试，不得伪造真实人物验收结果。

## Codex Prompt (English)

Task: Implement the POC-01 modern animation system in the Azeroth-Legend Godot client.

Engine: Godot 4.x Stable
Language: GDScript
Target: the verified original WoW human male warrior GLB and its retargeted animations.

Requirements:
1. Import the verified GLB character while preserving the original mesh, materials and selected equipment.
2. Integrate AnimationPlayer and AnimationTree.
3. Build a reusable state machine with:
   Idle, Walk, Run, Jump, Fall, Land, Attack, Hit and Death.
4. Blend Idle/Walk/Run based on movement speed.
5. Trigger Attack, Hit and Death through explicit functions/signals, not hardcoded input-only logic.
6. Keep character movement, camera and animation state management separate.
7. Support future weapon-specific animation sets.
8. Document root-motion policy; do not apply root movement twice.
9. Keep resource paths centralized and report missing clips clearly.
10. Provide a test scene and a short manual test procedure.

Do not introduce AzerothCore networking or multiplayer in POC-01.
Do not replace or edit the original source model.
Do not claim a clip works until it has been tested on the target character.

Create:
- scenes/characters/HumanWarrior.tscn
- scripts/character/animation_controller.gd
- any additional small reusable scripts required
- Docs/GODOT_POC01/POC01_ANIMATION_SYSTEM.md

Run headless validation if Godot is available. Report engine version, import results, parse errors and manual visual checks still required.
