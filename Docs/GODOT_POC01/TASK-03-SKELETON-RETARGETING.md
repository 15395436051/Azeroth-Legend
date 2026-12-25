# TASK-03 — Skeleton Analysis & Retargeting / 骨骼分析与动作重定向

## 前置条件

仅当 TASK-02 已确认可用的人物资源，并且已经在本地合法提取出单个角色样本后执行。没有实际模型时，只能输出分析工具或测试计划，不能声称重定向成功。

## 中文目标

保留原版人物网格、贴图和装备，分析原骨架能否承载现代人形动作。优先使用 Blender 和 glTF 2.0 中间格式；Godot 的 SkeletonProfileHumanoid/BoneMap 可作为映射工具，但不能假定自动映射完全正确。

## Codex Prompt (English)

Task: Analyze the extracted original WoW human male warrior skeleton and design a reproducible modern animation retargeting pipeline.

Prerequisites:
- Read ASSET_FORMAT_REPORT.md.
- Use only the locally extracted sample whose provenance and tool compatibility are documented.
- Never modify the original source files.
- Do not commit copyrighted source or extracted game assets.

Inspect the model in Blender or an established compatible tool:
1. Record armature and bone names.
2. Record parent-child hierarchy and bone count.
3. Inspect rest pose, bone axes/orientations and scale.
4. Inspect skinning and deformation around shoulders, elbows, hips, knees and spine.
5. Identify root/pelvis behavior and root-motion assumptions.
6. Identify hand, weapon and equipment attachment bones/transforms.
7. Record mesh/material/texture dependencies.

Design a source-to-humanoid mapping. Use Godot SkeletonProfileHumanoid and BoneMap only where the actual source skeleton supports the mapping. Document unmapped or ambiguous bones. Preserve the original skeleton as a source reference; if a retarget skeleton or corrective rig is required, create it as a separate documented layer.

Test a small animation set:
- Idle
- Walk
- Run
- One-handed sword attack
- Hit reaction
- Death

Check:
- Mesh deformation
- Foot sliding
- Root translation/rotation
- Weapon orientation
- Equipment attachment
- Animation timing and transitions

Create:
- Docs/GODOT_POC01/SKELETON_MAPPING.md
- Docs/GODOT_POC01/ANIMATION_RETARGETING.md

Include Blender/Godot versions, source asset identifiers (not the asset contents), conversion steps, export settings, known limitations and reproducibility notes.

Do not claim successful retargeting until the animations have been applied to and visually inspected on the actual extracted character.
