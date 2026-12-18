# NVIDIA/skills

⭐ 4,512 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/NVIDIA/skills) · [官网](https://docs.nvidia.com/skills) · 组织维护

**NVIDIA 官方 Agent 技能与插件目录：让编码代理运行其软件工作流**

NVIDIA 官方维护的 Agent Skills 与 Plugins 目录。Skills 是可移植指令集，教 AI 编码代理使用 NVIDIA 软件（Physical AI/机器人、仿真、CUDA-X 库、RAG 与 AI Blueprints、平台工具）；Plugins 将产品的技能与所需本地 MCP 服务器打包为单次安装。技能在各产品仓库维护并每日自动同步镜像至此，发布前经过签名、扫描与评估。通过 skills CLI（npx）安装到 Claude Code、Codex、Cursor、Gemini CLI 等代理，要求 CLI v1.5.16 以上。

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

- 通过 npx skills CLI 安装技能或整包插件到多个编码代理
- 技能每日从产品仓库自动同步镜像，发布前签名、扫描、评估
- nvidia-skill-finder 技能可搜索目录并按用例推荐安装
- npx skills update/list/check 提供更新、列举与过期预检

## 适用场景

- 让 Claude Code/Codex 等代理按官方指引调用 cuOpt、cuDF 等 NVIDIA 工具
- 为 CUDA C++/Python、CUDA-Q 开发安装官方指导技能
- 用插件一次性安装某 NVIDIA 产品的完整工具集与本地 MCP 服务器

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4025 --> 4524
    line [4066, 4084, 4098, 4106, 4113, 4126, 4155, 4167, 4178, 4196, 4213, 4245, 4299, 4323, 4336, 4349, 4368, 4383, 4414, 4425, 4434, 4444, 4452, 4462, 4468, 4483]
```

2026-11-19 4,066 → 2026-12-18 4,483（+417）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a874dd2b131e` · [字段定义](../../DATASET.md)*
