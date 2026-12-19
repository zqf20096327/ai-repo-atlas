# flxnsee/gamedev-toolkit

⭐ 8 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/flxnsee/gamedev-toolkit) · 个人维护

**给游戏开发 AI 编码代理的引擎技能与项目检查工具包**

面向游戏开发的 AI 代理技能集：6 个插件、18 个技能，覆盖 Godot 4、Unity、Unreal Engine 5、Blender、Roblox 与引擎无关的核心场景。每个引擎插件包含知识型技能与可执行检查脚本（如 godot-project-lint、unity-project-hygiene、roblox-luau-lint），脚本仅用 Python 标准库编写，多数无需安装对应引擎即可运行并可用于 CI。安装方式包括 Claude Code 插件市场、npx skills 命令、手动复制技能目录或直接运行脚本，并附 evals 评测与 GitHub Actions 模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个技能分属 6 个插件，覆盖 Godot/Unity/Unreal/Blender/Roblox
- 检查脚本仅依赖 Python 标准库，无需安装引擎即可在 CI 运行
- 遵循开放的 Agent Skills 规范，支持 Claude Code、Codex、Cursor 等代理
- 内置 evals：17 个任务在有/无技能两种条件下对比评分

## 适用场景

- 导出前让 AI 代理检查 Godot 项目中的旧版残留与缺失资源
- 在 CI 中对 Unity/Unreal/Roblox 项目做自动 lint 与清理检查
- 从 Blender 一键导出 .glb/.fbx 到各游戏引擎
- 用 GitHub Actions 模板做 Godot 无头测试与导出发布

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The game-dev toolkit for AI coding agents
> L26: Works with **Claude Code**, **Codex**, **Cursor** and any agent that supports Agent Skills.
> L62: Six plugins, 18 skills. Install only the engines you use. ✅ marks skills that ship a script

## 星数曲线

```mermaid
xychart-beta
    title "flxnsee/gamedev-toolkit 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 9
    line [3, 4, 7, 8, 8]
```

2026-11-30 3 → 2026-12-19 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e724f83db27e` · [字段定义](../../DATASET.md)*
