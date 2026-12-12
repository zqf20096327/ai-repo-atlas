# NVIDIA/skills

⭐ 4,434 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能与插件目录：装进 Claude Code 等编码代理使用**

NVIDIA 维护的 Agent Skills 与 Plugins 目录仓库：技能是可移植指令集，教 AI 编码代理使用 NVIDIA 软件（Physical AI 与机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints、平台工具）；插件将产品技能与所需本地 MCP 服务器打包为一次安装。技能与插件由各产品仓库每日自动同步镜像至此，发布前经过签名、扫描与评估，并通过 skills CLI 或各代理的插件市场安装。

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

- 技能与插件每日自动同步镜像，发布前签名、扫描并评估
- 支持 Claude Code、Codex、Cursor、OpenClaw、Hermes 等多种代理目标
- nvidia-skill-finder 技能可搜索目录并推荐所需技能
- 提供 npx skills update/list/check 进行安装、更新与清理

## 适用场景

- 在 Claude Code/Codex 中安装技能后让代理按 NVIDIA 指南调用 cuOpt 等 API
- 为 CUDA C++/Python 内核开发获取官方编码指导
- 为生物分子研究组合 BioNeMo NIM 微服务流程
- 查找适配自身代理（Kiro、Snowflake CoCo 等）的技能安装方式

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai
> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3925 --> 4470
    line [3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425]
```

2026-11-13 3,970 → 2026-12-12 4,425（+455）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `33ab69973aad` · [字段定义](../../DATASET.md)*
