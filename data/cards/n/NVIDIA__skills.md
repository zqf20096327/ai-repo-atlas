# NVIDIA/skills

⭐ 4,462 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**面向编程 agent 的 NVIDIA 产品技能与插件官方目录**

NVIDIA 官方维护的 agent 技能/插件目录：技能以可移植指令集形式教授 AI agent 使用 NVIDIA 软件（Physical AI 与机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints、平台工具）；插件将产品技能与本地 MCP 服务器打包为单次安装。技能由各产品仓库每日自动同步镜像至此，每个技能与 Verified 插件在发布前经过签名、扫描与评估。通过 skills CLI 安装到 Claude Code、Codex、Cursor、Gemini CLI 等 agent，提供 Skill Finder 技能辅助选择，并用 update/list/check 命令管理本地安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- skills CLI 支持多 agent 目标（Claude Code/Codex/Cursor/Gemini CLI/Kiro 等）
- 技能由产品仓库每日自动同步镜像，发布前经过签名、扫描与评估
- 插件捆绑产品技能与本地 MCP 服务器，发布至 build.nvidia.com 与主流 agent 市场
- 提供 Skill Finder 技能，按用例搜索目录并安装对应技能

## 适用场景

- 让编程 agent 按 NVIDIA 官方指引使用 cuOpt、cuDF、CUDA Python 等工具
- 为 BioNeMo 药物发现工作流安装技能组合
- 一次性为多个 agent 安装同一技能并保持更新

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3977 --> 4506
    line [4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425, 4434, 4444, 4452, 4462]
```

2026-11-17 4,021 → 2026-12-16 4,462（+441）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a3cad0f4c635` · [字段定义](../../DATASET.md)*
