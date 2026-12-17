# NVIDIA/skills

⭐ 4,468 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能与插件目录，装进编码代理使用**

NVIDIA 官方维护的 Agent Skills 与 Plugins 目录：Skills 是可移植指令集，教 AI 编码代理使用 NVIDIA 软件（Physical AI、机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints）；Plugins 将产品技能与本地 MCP 服务器打包为单一安装项。技能从各产品仓库经自动同步管线每日镜像到此，所有条目经签名、扫描与评估后发布，通过 skills CLI（npx）安装到 Claude Code、Codex、Cursor、Gemini CLI 等代理。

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

- 通过 npx skills CLI 安装到 Claude Code、Codex、Cursor、Gemini CLI 等多种代理
- 插件模式将产品技能与本地 MCP 服务器打包为单一安装项
- 条目经签名、扫描与评估，每日自动同步镜像
- 提供 NVIDIA Skill Finder 技能自动检索并安装匹配技能

## 适用场景

- 让编码代理按 NVIDIA 官方指引调用 cuOpt、cuDF、CUDA Python 等库
- 在 Claude Code/Codex/Cursor 中一键安装整套 NVIDIA 产品工具集
- 为 BioNeMo、Cosmos Data Factory 等工作流查找对应 agent 技能

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai
> L21: Install individual **skills** with the `skills` CLI, or install a whole product toolset as an NVIDIA Verified **plu

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 4006 --> 4510
    line [4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425, 4434, 4444, 4452, 4462, 4468]
```

2026-11-18 4,048 → 2026-12-17 4,468（+420）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bb650457f878` · [字段定义](../../DATASET.md)*
