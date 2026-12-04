# NVIDIA/skills

⭐ 4,323 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**面向编码 Agent 的 NVIDIA 产品技能与插件目录**

该仓库是 NVIDIA 官方维护的 Agent Skills 与插件目录：Skills 是教会 AI Agent 使用 NVIDIA 软件的指令集，覆盖 Physical AI、机器人、仿真、CUDA-X 库、RAG 与平台工具；Plugins 将一个产品的技能和所需的本地 MCP 服务器打包为单次安装。技能通过自动化同步流水线每日镜像到本仓库，发布前经过签名、扫描与评估。通过 skills CLI（npx）安装到 Claude Code、Codex、Cursor 等编码 Agent，要求 CLI 版本不低于 v1.5.16。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Skills/Plugins 双形态：单个技能经 npx skills add 安装，整组工具集作为 Verified Plugin 安装
- 支持 Claude Code、Codex、Cursor、OpenClaw、Hermes、Kiro 等多个 Agent 目标（--agent 参数）
- 提供 Skill Finder 技能自动检索并推荐合适技能
- 技能经签名、扫描与评估后每日同步镜像发布

## 适用场景

- 让编码 Agent 按 NVIDIA 官方指引使用 cuOpt、cuDF、BioNeMo 等产品
- 一次安装把某产品的全部技能打包进 Claude Code/Codex/Cursor
- 用 npx skills update/list/check 管理已装技能的更新与清理

## 场景标签

`编码 Agent` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3658 --> 4383
    line [3804, 3810, 3718, 3897, 3922, 3938, 3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323]
```

2026-11-01 3,804 → 2026-12-04 4,323（+519）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `1255d757371d` · [字段定义](../../DATASET.md)*
