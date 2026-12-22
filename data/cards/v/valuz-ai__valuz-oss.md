# valuz-ai/valuz-oss

⭐ 10 · Python · NOASSERTION · 推送 2026-10-13 · [GitHub](https://github.com/valuz-ai/valuz-oss) · [官网](https://valuz.io) · 组织维护 · 中文 README

**本地优先的多智能体工作站：组织 agent 团队完成项目任务**

一个开源、local-first 的 agent 工作站：用户可组建 agent 团队，每个 agent 可运行在自选的运行时与模型上（Claude Agent、Codex Agent、Valuz Agent），由 lead agent 将目标拆为依赖图并分派子任务、审查产出。Agent 循环与数据留在本机，仅出站流量到所配置的 LLM 提供方。技术栈为 Go CLI + FastAPI 后端 + React/Electron 前端，支持源码开发运行与 Docker 自托管浏览器部署；采用 Open Core 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目即 agent 团队：每个 agent 有独立角色、记忆与装备（skills + connectors/MCP）
- lead agent 按依赖图规划并分派子任务，驱动目标完成
- 运行时与模型中立，凭据存于系统 keychain
- 支持 Docker Compose 自托管与 macOS 桌面包打包

## 适用场景

- 在本机运行多 agent 团队推进研究、写作、产品规划类项目
- 为不同 agent 配置不同运行时与自有 API key
- 通过 Docker 在局域网自托管浏览器版 WebUI

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Valuz OSS is an open-source, **local-first agent workstation**. You assemble a
> L28: - **Goal-driven multi-agent Tasks.** A lead agent plans the work as a dependency
> L82: |Agent runtimes|claude-agent-sdk, codex CLI, DeepAgents + LangChain|

## 星数曲线

```mermaid
xychart-beta
    title "valuz-ai/valuz-oss 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `958786c9b091` · [字段定义](../../DATASET.md)*
