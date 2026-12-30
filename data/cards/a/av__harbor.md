# av/harbor

⭐ 3,369 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/av/harbor) · [官网](https://discord.gg/8nDRphrhSF) · 个人维护

**给本地 LLM 用户一键启动完整预配置服务栈的 CLI**

Harbor 是一个 CLI 与配套桌面应用，通过 `harbor up` 单命令以 Docker Compose 编排本地 LLM 全栈：推理后端（Ollama、llama.cpp、vLLM 等）、前端（Open WebUI 等）及搜索、语音、图像生成等配套服务，并自动完成跨服务接线。还提供 `harbor launch` 将本地后端接入宿主机上的编码 agent 工具、Boost 工作流链、配置 profile、命令历史，以及 `harbor eject` 导出独立 docker-compose 文件。作者定位其为本地 LLM 开发实验环境助手，而非部署方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令编排并预连推理后端、前端与配套服务
- harbor launch 将本地 OpenAI 兼容后端接入 claude/codex/copilot 等宿主工具
- Boost 可组合多步 agentic 工作流（研究、审计、风格检查）
- harbor eject 导出独立 docker-compose 配置

## 适用场景

- 本地一键起 Open WebUI + 推理后端跑模型
- 给本地编码 agent CLI 指定自建后端和模型
- 搭建本地 Web RAG、语音对话、图像生成环境
- 组合 MCP 与工作流服务做 LLM 流水线实验

## 场景标签

`聊天机器人` `RAG` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L28: Harbor is a CLI and companion app that lets you spin up a complete local LLM stack—backends like Ollama, llama.cpp,
> L292: - Harbor is not designed as a deployment solution, but rather as a helper for the local LLM development environmen

## 星数曲线

```mermaid
xychart-beta
    title "av/harbor 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3277 --> 3377
    line [3285, 3287, 3288, 3290, 3291, 3293, 3296, 3298, 3299, 3300, 3303, 3306, 3304, 3305, 3307, 3310, 3311, 3358, 3362, 3363, 3369]
```

2026-12-01 3,285 → 2026-12-30 3,369（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `88e76b320060` · [字段定义](../../DATASET.md)*
