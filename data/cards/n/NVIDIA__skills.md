# NVIDIA/skills

⭐ 4,368 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能与插件目录，装入编码代理使用**

NVIDIA 官方维护的 Agent Skills 与插件目录：技能是教 AI 编码代理使用 NVIDIA 软件的便携指令集，覆盖 Physical AI 与机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints 及平台工具；插件将某产品的技能加所需的本地 MCP 服务器打包为一次安装。技能与插件由各产品仓库通过自动同步管线每日镜像到本目录，发布前经签名、扫描与评估，通过 skills CLI 安装进 Claude Code、Codex、Cursor 等代理。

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

- 通过 skills CLI 安装技能、按 plugin marketplace 安装 Verified Plugin
- 技能与插件经自动同步管线每日镜像，发布前签名、扫描并评估
- 支持 Claude Code、Codex、Cursor、OpenClaw、Hermes、Kiro 等多个代理目标
- Skill Finder 技能可搜索目录并推荐安装

## 适用场景

- 让编码代理按官方流程调用 cuOpt、cuDF、BioNeMo 等 NVIDIA 工具
- 把整套产品工具链以插件形式一次性装入代理
- 在多个代理中同步安装并保持技能更新

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3653 --> 4433
    line [3718, 3897, 3922, 3938, 3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368]
```

2026-11-07 3,718 → 2026-12-07 4,368（+650）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `439c168ef411` · [字段定义](../../DATASET.md)*
