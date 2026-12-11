# NVIDIA/skills

⭐ 4,414 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**为 Claude Code/Codex 等 agent 安装 NVIDIA 产品技能的官方目录**

NVIDIA 官方维护的 Agent Skills 与 Plugins 目录仓库：Skills 是教 AI 编码 agent 使用 NVIDIA 软件的便携指令集，覆盖 Physical AI 与机器人工作流、仿真、CUDA-X 库、RAG 与 AI Blueprints 及平台工具；Plugins 将产品的技能与所需的本地 MCP 服务器打包为单一安装。技能通过每日自动同步管线从各产品仓库镜像至此，每个技能与 Verified Plugin 在发布前经过签名、扫描与评估，支持通过 skills CLI 或插件市场安装到 Claude Code、Codex、Cursor 等 agent。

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

- Skills 与 Plugins 双目录结构，插件附带产品所需的本地 MCP 服务器
- npx skills CLI 支持按 agent 目标（claude-code/codex/cursor/kiro 等）安装、更新与列表浏览
- 每日自动同步管线镜像各产品仓库技能，发布前签名、扫描与评估
- NVIDIA Skill Finder 技能可搜索目录并推荐安装

## 适用场景

- 让编码 agent 按 NVIDIA 官方指引操作 cuOpt、cuDF、BioNeMo 等产品
- 一次性为多个 AI 编码 agent 安装同一套 NVIDIA 技能
- 在 Claude Code 中通过插件市场安装整套产品工具集

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3905 --> 4460
    line [3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4414]
```

2026-11-12 3,951 → 2026-12-11 4,414（+463）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `972e0a9736dc` · [字段定义](../../DATASET.md)*
