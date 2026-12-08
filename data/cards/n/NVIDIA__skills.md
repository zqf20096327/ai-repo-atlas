# NVIDIA/skills

⭐ 4,383 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能/插件目录，装进编码代理使用 NVIDIA 工作流**

NVIDIA 官方维护的 Agent Skills 与 Plugins 目录：技能是指导 AI 编码代理正确使用 NVIDIA 软件的便携指令集，覆盖 Physical AI 与机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints 等；插件将产品的多个技能与所需的本地 MCP 服务器打包为一次安装。技能从各产品仓库每日自动镜像至此，每个技能与 Verified Plugin 在发布前经过签名、扫描与评估。通过 skills CLI 安装到 Claude Code、Codex、Cursor 等代理，并持续新增与更新条目。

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

- 通过 npx skills CLI 安装技能，支持指定单个技能、目标代理与免交互安装
- Verified Plugin 将技能与本地 MCP 服务器打包为单次安装
- 技能每日自动同步镜像，发布前经过签名、扫描与评估
- nvidia-skill-finder 技能可搜索目录并推荐所需技能与插件

## 适用场景

- 让编码代理按官方流程调用 cuOpt、cuDF、BioNeMo 等 NVIDIA 工具
- 为 Claude Code/Codex/Cursor 一键安装某产品的完整技能工具集
- 规划 LLM 推理服务的 GPU 选型与部署配置

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3850 --> 4415
    line [3897, 3922, 3938, 3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4368]
```

2026-11-08 3,897 → 2026-12-08 4,368（+471）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `8ff1d06b8c3f` · [字段定义](../../DATASET.md)*
