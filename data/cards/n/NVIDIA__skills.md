# NVIDIA/skills

⭐ 4,589 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 agent 技能与插件目录，装入 Claude Code 等编程 agent 使用**

NVIDIA 维护的 Agent Skills 与 Plugins 目录：skills 是教 AI agent 使用 NVIDIA 软件的可移植指令集，覆盖 Physical AI/机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints 及平台工具；plugins 将一个产品的 skills 连同所需的本地 MCP server 打包为单次安装。skills 由各产品仓库经自动化流水线每日镜像至此，所有 skill 与 Verified Plugin 在发布前经过签名、扫描与评估。通过 skills CLI 安装到 Claude Code、Codex、Cursor、Gemini CLI 等多种 agent，并发布到 build.nvidia.com 与主流 agent 市场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 skills CLI（npx skills）按 agent/技能名安装与更新技能
- 插件形式打包产品的全部 skills 及所需本地 MCP server
- 所有 skill 与 Verified Plugin 发布前经过签名、扫描与评估
- 每日自动同步镜像各产品仓库中的 skills

## 适用场景

- 让编程 agent 按 NVIDIA 官方指引操作 cuOpt、cuDF、BioNeMo 等产品
- 一次安装某 NVIDIA 产品的完整工具集（插件）
- 在 Claude Code、Codex、Cursor 等多个 agent 间同步安装同一组技能

## 场景标签

`编码 Agent` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai
> L21: Install individual **skills** with the `skills` CLI, or install a whole product toolset as an NVIDIA Verified **plu

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4066 --> 4636
    line [4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425, 4434, 4444, 4452, 4462, 4468, 4483, 4512, 4538, 4558, 4576, 4589]
```

2026-11-24 4,113 → 2026-12-23 4,589（+476）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1a63a7783a73` · [字段定义](../../DATASET.md)*
