# TASK-00 — Repository Audit / 仓库审计

## 中文操作说明

在 Windows 10 的 Codex 中打开仓库根目录 `D:\Azeroth-Legend`，确认工作区没有需要保留但尚未提交的改动，再把下面英文指令交给 Codex。

本任务只检查和写报告，不实现游戏功能。不得删除 UE5.5 文件，不得修改 AzerothCore 服务端，不得改动原版客户端资源。

## Codex Prompt (English)

You are working in the Azeroth-Legend repository.

Repository path: D:\Azeroth-Legend

The active client direction is Godot 4.x. UE5.5 development is paused, not deleted. The existing AzerothCore 3.3.5a server must remain unchanged. Original WoW client assets are believed to be under the existing client directory, but their exact formats are unknown.

POC-01 goal: preserve one original WoW human male warrior's appearance, mesh, textures and selected equipment, then validate modern humanoid animation retargeting in Godot.

Perform a read-only repository audit.

Requirements:
1. Inspect the repository structure, current Git branch, remotes and working-tree status.
2. Identify existing UE5.5 files and preserve them.
3. Identify the AzerothCore server directories and do not modify them.
4. Inspect the client directory structure without modifying or bulk-extracting assets.
5. Check whether a Godot project or existing asset tools already exist.
6. Identify possible path conflicts with the proposed ClientGodot and Tools directories.
7. Do not discard, reset, clean, stash, or overwrite user changes.
8. Do not upload or copy copyrighted WoW assets.
9. Do not create a branch or commit unless explicitly requested by the user.

Create Docs/GODOT_POC01/REPOSITORY_AUDIT.md containing:
- Repository overview
- Current branch and working-tree status
- Existing UE5.5 and server directories
- Client asset directory findings
- Existing tools and project files
- Potential conflicts
- Safe recommended Godot project location
- Exact next steps

At the end, report every file created or modified and any unresolved issue. If the working tree contains uncommitted changes, stop before any operation that could overwrite them.
