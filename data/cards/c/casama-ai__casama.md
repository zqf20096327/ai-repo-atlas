# casama-ai/casama

⭐ 11 · Dart · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/casama-ai/casama) · [官网](https://casama.ai) · 组织维护

**开源自托管 AI Agent 平台：每个机器人配独立沙箱 Linux 电脑**

开源 AI Agent 平台，每个 bot 运行在隔离的 Linux 沙箱（gVisor）中，带浏览器、shell 与文件系统。Bot 具备持久记忆、定时任务与触发器、63+ 应用集成（Gmail、GitHub、Slack 等），在发消息、花钱或执行破坏性命令前有审批检查点。仓库开放多端客户端（iOS/Android/macOS/Windows/Linux/web/手表）、浏览器扩展、SDK、CLI、MCP 服务器与安全规则；Casama Engine（API/worker/agent 等核心）不在仓库内，通过 Casama Cloud 或付费许可的自托管镜像使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bot 运行于独立 gVisor Linux 沙箱，可实时观看或接管
- 63+ 应用集成、持久记忆与定时/触发任务
- BYOK 接入 OpenAI/Anthropic/Google/OpenRouter 或 Ollama/vLLM 等 OpenAI 兼容服务
- 审批检查点、安全规则与出口网络守卫

## 适用场景

- 让 bot 自动操作网页应用（如查询航班）并全程可监督
- 为个人或团队搭建带审批机制的自动化 Agent
- 通过 SDK、CLI 或 MCP 服务器在其上构建扩展

## 场景标签

`GUI 自动化` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Casama™: Open-source AI agent platform where every AI teammate gets its own sandboxed Linux computer.
> L43: Casama is an AI agent platform where each bot runs on its own isolated Linux computer (gVisor sandbox with a browse
> L45: Bring your own models (OpenAI, Anthropic, Google, OpenRouter, or any OpenAI-compatible server such as Ollama, vLLM,

## 星数曲线

```mermaid
xychart-beta
    title "casama-ai/casama 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 12
    line [5, 7, 8, 9, 10, 11, 11]
```

2026-12-04 5 → 2026-12-31 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cbb0cb8f8f52` · [字段定义](../../DATASET.md)*
