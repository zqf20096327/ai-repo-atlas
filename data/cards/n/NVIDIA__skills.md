# NVIDIA/skills

⭐ 4,299 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能与插件目录，装入 Claude Code 等 agent 使用 NVIDIA 产品**

NVIDIA 维护的官方 Agent Skills 与 Plugins 目录：Skills 是教会 AI agent 正确使用 NVIDIA 软件的可移植指令集，覆盖 Physical AI/机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints 及平台工具；Plugins 将某产品的技能连同本地 MCP 服务器打包为单一安装。技能由各产品仓库每日自动同步镜像至此，发布前经签名、扫描与评估。通过 skills CLI（npx）或插件市场安装到 Claude Code、Codex、Cursor 等 agent，需 CLI v1.5.16 及以上。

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

- 通过 npx skills add 命令安装技能，支持 --agent 指定多个目标 agent
- 插件目录覆盖 CUDA-X 各产品线（BioNeMo、cuDF、cuOpt、CUDA-Q、DeepStream 等）
- 技能每日自动同步镜像，发布前签名、扫描并评估
- 提供 NVIDIA Skill Finder 技能，按用途检索并安装合适技能

## 适用场景

- 让编码 agent 按 NVIDIA 官方指引调用 cuOpt、cuDF 等 CUDA-X 库
- 为 Claude Code/Codex/Cursor 一键安装某 NVIDIA 产品的完整工具集插件
- 用 Skill Finder 为自己的工作流找到并安装对应技能
- 运行 BioNeMo 分子模拟与药物发现流水线时获取 agent 操作指引

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Official, NVIDIA-verified Agent Skills & Plugins for Claude Code, Codex, and other coding agents.**
> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 3660 --> 4357
    line [3798, 3804, 3810, 3718, 3897, 3922, 3938, 3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299]
```

2026-10-31 3,798 → 2026-12-03 4,299（+501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e0aba1064764` · [字段定义](../../DATASET.md)*
