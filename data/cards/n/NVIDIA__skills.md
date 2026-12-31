# NVIDIA/skills

⭐ 4,670 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**面向 coding agent 的 NVIDIA 产品技能与插件官方目录**

NVIDIA 官方维护的 Agent Skills 与 Plugins 目录：技能是教 AI 编码代理使用 NVIDIA 软件的便携指令集，覆盖 Physical AI/机器人、仿真、CUDA-X、RAG 与 AI Blueprints 等产品线；插件则把一个产品的技能连同所需本地 MCP 服务器打包为单一安装单元。技能在各自产品仓库维护并经每日自动同步镜像至此，发布前统一签名、扫描与评估。通过 skills CLI（npx）或各 agent 的插件市场安装，支持 Claude Code、Codex、Cursor、Gemini CLI 等多个目标代理，并要求 CLI v1.5.16 以上。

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

- 一个目录统一收录 NVIDIA 全产品线的技能与插件，每日自动同步
- 经签名、扫描、评估的 NVIDIA Verified Plugin
- npx skills CLI 支持按 --agent 定向安装到多种编码代理
- NVIDIA Skill Finder 技能可搜索目录并推荐安装

## 适用场景

- 让 Claude Code/Codex 等代理按官方指引使用 CUDA、cuDF 等 NVIDIA 工具
- 为 Robotics/Physical AI 与仿真工作流装配代理技能
- 通过插件一次性安装某 NVIDIA 产品的完整工具集

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4203 --> 4712
    line [4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425, 4434, 4444, 4452, 4462, 4468, 4483, 4512, 4538, 4558, 4576, 4589, 4600, 4608, 4619, 4630, 4639, 4667, 4670]
```

2026-12-02 4,245 → 2026-12-31 4,670（+425）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ad8505d609cf` · [字段定义](../../DATASET.md)*
