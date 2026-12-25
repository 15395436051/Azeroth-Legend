# TASK-02 — WoW Asset Audit / 魔兽资源格式识别

## 中文操作说明

本任务是 POC-01 的关键前置条件。当前人物模型格式未知，因此必须先盘点文件、识别格式和查找兼容工具。不要假定扩展名就代表文件真实格式，也不要批量解包整个客户端。

## Codex Prompt (English)

Task: Audit original World of Warcraft 3.3.5a client assets for Azeroth-Legend POC-01.

Repository: D:\Azeroth-Legend
Candidate source directory: client/
Target: one original human male warrior character, with only the minimum required textures, skeleton and equipment assets.

The actual model format is UNKNOWN. Do not assume FBX, OBJ, M2 or any other format without evidence.

Rules:
- Treat original client assets as read-only.
- Do not bulk-extract archives.
- Do not modify, rename or delete source assets.
- Do not upload original WoW assets or extracted copyrighted assets to GitHub.
- Do not write a new parser before checking existing maintained open-source tools and their version compatibility.
- Do not claim a tool supports WoW 3.3.5a unless verified from documentation, source or a reproducible test.

Tasks:
1. Inventory the client directory and identify archive/container formats.
2. Identify files by extension, file signature/magic bytes and plausible structure.
3. Search specifically for relevant model, skin, texture, animation and equipment resources (including M2, SKIN, BLP and related formats where present).
4. Determine how character models are selected and assembled in the available client data.
5. Identify candidate human male character model assets and their dependencies.
6. Identify candidate extraction/viewer/conversion tools; record repository URL, license, maintenance status and verified version support.
7. Recommend the smallest safe extraction procedure for one character.
8. Record file paths and dependencies without copying the assets.

Create Docs/GODOT_POC01/ASSET_FORMAT_REPORT.md with:
- Client directory layout
- Archive formats and evidence
- Candidate character resources
- Texture/skin/animation dependencies
- Candidate tools and compatibility evidence
- Unknowns and risks
- Minimal extraction procedure
- Exact next manual action

Create a machine-readable inventory (CSV or JSON) only if it is practical and does not require copying assets.

Do not begin conversion in this task. Do not infer that an asset is usable until a parser or viewer successfully opens it. At the end, distinguish verified facts from hypotheses.
