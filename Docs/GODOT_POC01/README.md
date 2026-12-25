# Azeroth-Legend — Godot POC-01 实施计划

> 状态：规划/待执行。本文档定义 Godot 客户端的第一个概念验证，不代表模型转换或动画重定向已经完成。

## 1. 本阶段决策

- 当前客户端引擎：Godot 4.x Stable（具体小版本以团队锁定版本为准）。
- UE5.5：暂停开发；保留现有文件，不删除、不迁移、不覆盖。
- 服务端：继续使用现有 AzerothCore 3.3.5a；POC-01 不连接或修改服务端。
- 目标：保留一个原版 WoW 人类男性战士的外观、网格、贴图和装备，验证现代人形动作能否可靠地重定向到该角色。
- 开发语言：先使用 GDScript；只有出现明确性能或互操作需求时再引入 C# / GDExtension。
- 中间资源格式：优先 glTF 2.0 / GLB；原始资源保持只读。

## 2. POC-01 范围

### 必须完成
1. 创建可运行的 Godot 4.x 3D 客户端骨架工程。
2. 对现有 client 目录做只读盘点，确认实际资源容器、模型、贴图和动画格式。
3. 只提取一个人类男性战士样本及必要的贴图、骨骼、装备资源。
4. 检查源骨架、骨骼层级、Rest Pose、蒙皮、武器挂点和装备挂点。
5. 建立源骨架到标准人形骨架的映射方案。
6. 将至少 Idle、Walk、Run、Attack、Hit、Death 六种动作应用到原版角色。
7. 在 Godot 中运行第三人称测试场景，记录问题并完成验收报告。

### 明确不做
- AzerothCore 登录、世界服协议、网关或网络同步。
- 完整 ADT/WMO 地图转换。
- 怪物、任务、副本、背包、技能、经济和 UI 全系统。
- 批量转换整个客户端资源。
- 未经许可上传原版 WoW 资源或第三方商业动作包。

## 3. 推荐目录

```text
Azeroth-Legend/
├── client/                         # 原始客户端资源，只读
├── ClientGodot/
│   ├── project.godot
│   ├── scenes/main/Main.tscn
│   ├── scenes/characters/HumanWarrior.tscn
│   ├── scripts/character/
│   ├── scripts/camera/
│   ├── assets/characters/
│   ├── assets/animations/
│   └── tests/
├── Tools/
│   ├── ModelAudit/
│   ├── ModelConverter/
│   ├── AnimationConverter/
│   └── SkeletonAnalyzer/
├── LocalAssets/WoW335/              # 本地私有素材，不提交 Git
│   ├── Original/
│   ├── Extracted/
│   ├── Converted/
│   ├── Animation/
│   └── Reports/
└── Docs/
    ├── GODOT_POC01/
    └── GODOT_RENDERING/
```

如仓库已有同名目录或规范，先检查并兼容，不要覆盖已有文件。

## 4. 技术架构

- CharacterBody3D：角色移动和碰撞。
- SpringArm3D + Camera3D：第三人称相机。
- AnimationPlayer：动画片段管理。
- AnimationTree：状态机、混合和过渡。
- Skeleton3D / BoneMap / SkeletonProfileHumanoid：在实际骨架适配后使用；不能假设自动映射必然成功。
- Blender：源骨架检查、动作适配和 glTF 导出。
- GLB：Godot 与 DCC 工具之间的主要交换格式。

移动逻辑与动画逻辑分离。攻击、受击、死亡等动作由独立状态/事件触发，避免把战斗逻辑耦合进移动脚本。

## 5. 执行顺序

1. TASK-00：仓库审计与安全检查。
2. TASK-01：创建最小可运行 Godot 工程。
3. TASK-02：只读盘点 WoW 3.3.5a 客户端资源，识别格式和候选人物。
4. 人工确认提取对象与工具许可后，提取单个角色样本。
5. TASK-03：骨骼分析、映射和动画重定向验证。
6. TASK-04：Godot 动画状态机和第三人称展示。
7. 运行验收清单，提交代码、工具和文档。

不得跳过 TASK-02 直接猜测模型格式或编写转换器。

## 6. 重要风险与处理原则

- M2/SKIN/BLP/WMO/ADT 等格式不是 Godot 原生资源格式；必须先识别实际格式，再选择经过验证的解析/转换工具。
- 保留外观不等于可以原样复用全部旧动画。需要确认骨架拓扑、Rest Pose、骨骼朝向和蒙皮。
- 武器/装备挂点可能依赖源骨骼名称或特定变换；重定向后必须逐项检查。
- 根运动和原地动作需要明确约定，避免角色移动重复计算。
- 所有转换结果记录工具版本、参数、输入文件哈希和输出路径，保证可重复。
- 公开仓库只提交自有代码、文档和允许公开的测试资源；本地原始素材与提取结果不提交。

## 7. 验收概要

- Godot 项目可打开、可运行，无缺失资源和脚本错误。
- 原版战士模型、贴图和选定装备正确显示。
- Idle、Walk、Run、Attack、Hit、Death 六类动作可播放。
- 动作切换无明显骨骼错位、严重网格变形或武器方向错误。
- 第三人称移动、转向和摄像机正常。
- 产出资产格式报告、骨骼映射报告、动画适配说明和验收报告。

## 8. Codex 任务入口

- [TASK-00 仓库审计](TASK-00-REPOSITORY-AUDIT.md)
- [TASK-01 Godot 工程](TASK-01-GODOT-FOUNDATION.md)
- [TASK-02 资源格式识别](TASK-02-ASSET-AUDIT.md)
- [TASK-03 骨骼与动作重定向](TASK-03-SKELETON-RETARGETING.md)
- [TASK-04 Godot 动画系统](TASK-04-ANIMATION-SYSTEM.md)
- [验收清单](ACCEPTANCE.md)
- [Godot 渲染配置与画质升级方案](../GODOT_RENDERING/RENDERING_PLAN.md)
- [渲染测试 Codex 任务](../GODOT_RENDERING/CODEX_TASKS.md)
- [渲染管线示意图](../GODOT_RENDERING/graphics-pipeline.svg)
- [画质档位示意图](../GODOT_RENDERING/quality-tiers.svg)
- [视觉升级层次示意图](../GODOT_RENDERING/visual-upgrade-layers.svg)
- [RTX 3080 / 4080 性能测试矩阵](../GODOT_RENDERING/rtx-benchmark-matrix.svg)

## 9. 官方技术参考

- Godot 下载：https://godotengine.org/download/
- Godot 资源导入：https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/index.html
- Godot 人形骨骼重定向：https://docs.godotengine.org/en/stable/tutorials/animation/retargeting_3d_skeletons.html
- Godot AnimationTree：https://docs.godotengine.org/en/stable/tutorials/animation/animation_tree.html
- Blender：https://www.blender.org/download/
