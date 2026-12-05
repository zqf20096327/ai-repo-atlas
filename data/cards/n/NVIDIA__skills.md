# NVIDIA/skills

⭐ 4,336 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能目录：为编码 agent 安装 NVIDIA 产品技能**

NVIDIA 官方维护的 Agent Skills 与插件目录：技能以可移植指令集形式教会 AI agent 使用 NVIDIA 软件（Physical AI、机器人、仿真、CUDA-X、RAG、AI Blueprints 等），插件则将某产品的技能与本地 MCP 服务器打包为单次安装。技能经每日自动同步从各产品仓库镜像至此，每个技能与 Verified Plugin 在发布前经过签名、扫描与评估，可安装到 Claude Code、Codex、Cursor 等 agent。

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

- 技能与插件双形态目录，每日自动同步镜像
- 通过 skills CLI（npx）安装，支持 --agent 指定多 agent 目标
- 全部技能与 Verified Plugin 经签名、扫描与评估
- 提供 Skill Finder 技能，按用例自动搜索并推荐安装

## 适用场景

- 让编码 agent 按 NVIDIA 官方指引调用 cuOpt、cuDF 等 CUDA-X 库
- 一键为 Claude Code/Codex/Cursor 安装整套 NVIDIA 产品技能包
- 为生物分子研究、编译器调优等任务查找对应技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L15: Skills are portable instruction sets that teach AI agents how to use NVIDIA software optimally: Physical AI and rob
> L17: This repository is a catalog of both. Skills are maintained in their respective product repos and mirrored here dai
> L21: Install individual **skills** with the `skills` CLI, or install a whole product toolset as an NVIDIA Verified **plu

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/skills 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 3657 --> 4397
    line [3810, 3718, 3897, 3922, 3938, 3951, 3970, 3989, 4004, 4021, 4048, 4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336]
```

2026-11-02 3,810 → 2026-12-05 4,336（+526）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9a45cf4da8be` · [字段定义](../../DATASET.md)*
