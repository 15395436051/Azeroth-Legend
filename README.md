# Azeroth-Legend

**A community-driven 3D MMORPG client project built around AzerothCore 3.3.5a, Godot 4.x, and a modernized classic Warcraft visual style.**

> **Project status:** Early development planning and technical proof-of-concept (POC) preparation. This repository is not a playable game, and the Godot client, asset pipeline, and network integration are not yet complete.

[简体中文](#项目简介)

---

## Project vision

Azeroth-Legend aims to build an independent modern 3D MMORPG client while reusing an existing AzerothCore 3.3.5a server foundation.

The visual direction is to **preserve the recognizable classic Warcraft characters, creatures, equipment, and world identity while modernizing character animation, lighting, materials, shadows, weather, and combat effects**.

The project is intended to be developed in public through documented tasks, small verifiable milestones, and pull requests. Contributions are welcome when they follow the project's technical and asset-licensing rules.

## Current technical direction

| Area | Current direction |
|---|---|
| Server | AzerothCore 3.3.5a, running on Linux |
| Client engine | Godot 4.x (official direction); Unreal Engine 5.5 is paused |
| Main client language | GDScript first; use C# or native extensions only when justified |
| Asset interchange | glTF 2.0 / GLB, after source-format inspection and conversion |
| Asset inspection | Audit original client files before selecting import or conversion tools |
| Animation workflow | Inspect source skeletons, establish a humanoid retargeting workflow, then build the animation state machine |
| Rendering | Godot Forward+ for desktop; target balanced 1440p high-quality visuals and performance |
| Network | Reuse compatible open-source protocol code where practical; design and validate the client/server integration separately |

These are project directions, not claims that the systems are already implemented.

## Visual and gameplay principles

- Preserve the identity and readability of classic Warcraft characters, creatures, equipment, and environments.
- Replace or improve character motion with a modern animation set while retaining the original character appearance and equipment.
- Improve lighting, shadows, materials, atmosphere, weather, water, and combat effects without indiscriminately removing the classic art direction.
- Keep gameplay-critical logic server-authoritative: movement validation, combat results, damage, loot, inventory, and character persistence.
- Profile performance with repeatable scenes and documented hardware settings before making optimization claims.

## POC-01: character and animation

The first client proof-of-concept focuses on one representative Warcraft character and a small, testable third-person scene.

Planned acceptance scope:

- Import and display the selected original character mesh, textures, and equipment, subject to format and licensing checks.
- Establish a repeatable skeleton inspection and animation-retargeting workflow.
- Demonstrate Idle, Walk, Run, Attack, Hit, and Death animations.
- Add basic third-person camera and character control.
- Verify that the original character appearance is preserved while the motion is modernized.

POC-01 does **not** attempt to deliver the full MMORPG, world streaming, creature AI, quests, inventory, combat networking, or AzerothCore connectivity.

See:
- [Godot POC-01 overview](Docs/GODOT_POC01/README.md)
- [POC-01 acceptance criteria](Docs/GODOT_POC01/ACCEPTANCE.md)
- [Godot rendering plan](Docs/GODOT_RENDERING/RENDERING_PLAN.md)
- [Godot rendering Codex tasks](Docs/GODOT_RENDERING/CODEX_TASKS.md)

## Rendering direction

The desktop rendering plan uses Godot Forward+ as the starting point, with Medium, High, and Ultra quality tiers. The initial performance target is 1440p High, with profiling on the actual RTX 3080 / RTX 4080 hardware available to the team.

Lighting, shadows, ambient effects, volumetric fog, reflections, particles, character counts, and draw calls must be evaluated in representative test scenes. Performance targets are not considered achieved until measurements are recorded.

Original project diagrams:
- [Graphics pipeline](Docs/GODOT_RENDERING/graphics-pipeline.svg)
- [Quality tiers](Docs/GODOT_RENDERING/quality-tiers.svg)
- [Visual upgrade layers](Docs/GODOT_RENDERING/visual-upgrade-layers.svg)
- [RTX benchmark matrix](Docs/GODOT_RENDERING/rtx-benchmark-matrix.svg)

## Repository structure

```text
Docs/          Project plans, technical specifications, POC tasks, and diagrams
client/        Future Godot client project and client-side code
server/        AzerothCore integration notes, modules, and server-side changes
gateway/       Protocol gateway or adapter experiments, if required
tools/         Asset inspection, conversion, and developer utilities
database/      Versioned schema changes and migrations
```

Directories may be added as implementation begins. Their presence in this outline does not imply that those components are already implemented.

## Development roadmap

1. Audit the repository, existing AzerothCore 3.3.5a source, and local client asset formats.
2. Establish the minimal Godot project and a reproducible asset-inspection workflow.
3. Complete POC-01 character import, skeleton analysis, animation retargeting, and third-person control.
4. Build and profile the rendering test scene on the target desktop hardware.
5. Evaluate protocol reuse and design a safe client/server integration prototype.
6. Expand incrementally into world rendering, character networking, combat, creatures, and persistent gameplay.

Development tasks and acceptance criteria should be documented before implementation. Use feature branches and pull requests for collaborative changes.

## Contribution and asset policy

- Audit existing code and assets before modifying them.
- Prefer isolated modules, adapters, and small reviewable changes over invasive server-core changes.
- Do not overwrite a working server, database, configuration, or source tree.
- Never commit passwords, tokens, database dumps, private server data, compiled output, or locally supplied game client data.
- Do not upload extracted Warcraft models, maps, textures, sounds, fonts, or other third-party copyrighted assets unless redistribution is explicitly permitted.
- Commit only original work, code, documentation, and assets that are owned by the contributor or licensed for redistribution.
- Document protocol changes, asset provenance, and database migrations.

## Disclaimer

Azeroth-Legend is an independent community project and is not affiliated with, endorsed by, or sponsored by Blizzard Entertainment. Warcraft and related names and assets may be trademarks or property of their respective rights holders. All third-party rights remain with their owners.

---

# 项目简介

Azeroth-Legend 是一个面向现代 3D MMORPG 的独立客户端开发项目。项目计划以 **AzerothCore 3.3.5a** 作为服务端基础，使用 **Godot 4.x** 开发全新的桌面客户端。

项目的核心视觉目标是：**保留魔兽经典人物、怪物、装备和世界的辨识度，同时升级人物动作、光照、阴影、材质、天气环境和战斗特效。** 项目不再以 UE5.5 作为当前客户端开发路线；UE5.5 暂停，Godot 是目前正式采用的方向。

## 当前技术路线

- **服务端：** AzerothCore 3.3.5a，运行于 Linux。
- **客户端：** Godot 4.x，面向桌面平台。
- **开发语言：** 优先使用 GDScript；确有必要时再评估 C# 或原生扩展。
- **资源流程：** 先检查原始客户端资源格式，再建立资源导入和转换流程；glTF 2.0 / GLB 作为中间交换格式。
- **动画：** 保留原版人物外观和装备，重点研究骨骼检查、动画重定向和现代动作状态机。
- **画面：** 采用 Godot Forward+ 作为桌面端渲染起点，在保留经典美术风格的前提下升级光影、材质和特效。
- **网络：** 优先评估复用成熟的开源协议实现，再设计客户端与 AzerothCore 的兼容接入方式。

以上是当前确定的技术方向，不代表相关功能已经开发完成。

## 第一阶段：POC-01 魔兽人物与 Modern 动作

第一阶段不追求直接做出完整 MMORPG，而是先完成一个可验证的人物动画样板：

1. 选取一个代表性魔兽人物，检查原始模型、贴图、装备和骨骼格式。
2. 在 Godot 中导入并显示人物，尽可能保留原版外观。
3. 建立骨骼检查和动作重定向流程。
4. 实现 Idle、Walk、Run、Attack、Hit、Death 六种动作。
5. 完成基础第三人称摄像机和人物控制。
6. 记录导入问题、性能数据和验收结果。

POC-01 暂不包含完整地图、怪物 AI、任务系统、背包系统、完整战斗网络和 AzerothCore 联机接入。

## 画面升级方向

项目采用 Godot Forward+ 桌面渲染方案，规划 Medium、High、Ultra 三档画质。初始性能测试目标为 1440p High，并根据实际 RTX 3080 / RTX 4080 硬件进行测试和记录。

画面升级重点包括：
- 保留经典人物、怪物和装备的外观辨识度。
- 改善光照、动态阴影、环境氛围和材质表现。
- 逐步升级天气、水面、植被和战斗技能特效。
- 通过真实场景测试角色数量、粒子、动态灯光、Draw Calls 和帧时间。
- 没有实测数据之前，不宣称性能目标已经达到。

## 项目当前状态

目前仓库主要包含技术路线、POC-01 开发任务、渲染方案和协作文档。项目尚未完成可玩的客户端，也尚未完成 Godot 客户端与 AzerothCore 的网络整合。

欢迎开发者通过 Issue 和 Pull Request 参与。请先阅读 POC 文档和资源版权要求，再提交代码或资源。

## 重要说明

本项目为独立社区开发项目，与 Blizzard Entertainment 没有任何隶属、授权、赞助或官方合作关系。未经明确授权，不得将魔兽世界客户端提取的模型、地图、贴图、声音、字体等第三方版权资源上传到公开仓库。公开仓库只存放原创代码、文档及明确允许再分发的内容。
