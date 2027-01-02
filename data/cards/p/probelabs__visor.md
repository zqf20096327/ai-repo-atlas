# probelabs/visor

⭐ 28 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/probelabs/visor) · [官网](https://probelabs.com/visor) · 组织维护

**YAML 定义多步 AI 流水线的工作流引擎，支持多种运行方式**

开源工作流引擎，用 YAML 配置文件将 shell 命令、AI 提供方、MCP 工具、HTTP 调用和自定义脚本编排为依赖感知的 DAG。同一配置可在 CLI、GitHub Action、Slack/Telegram/WhatsApp/Teams/Email 机器人及 HTTP 服务器等界面运行。内置助手框架（assistant、code-talk、intent-router 三个工作流），提供 Liquid 模板、JavaScript 转换、forEach 扇出、失败路由与 YAML 原生集成测试。以 npm 包分发，需 Node.js/TypeScript 运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 驱动的多步 AI 流水线，依赖 DAG 与并行执行
- 支持 Gemini、Claude、OpenAI、Bedrock 多提供方及 MCP/UTCP 工具调用
- 8 种运行模式共享同一配置（CLI/GitHub Action/多种机器人/HTTP 服务器）
- 内置 YAML 集成测试框架，支持 fixtures、mocks 与断言

## 适用场景

- 在 PR 上自动运行 AI 代码审查并发表评论
- 构建带工具调用的团队聊天助手（Slack/Teams 等）
- 将 shell 命令、HTTP 调用与 AI 步骤编排为多步自动化

## 场景标签

`工作流自动化` `代码审查` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L12: Visor is an open-source workflow engine that lets you define multi-step AI pipelines in YAML. Wire up shell command
> L19: - **AI orchestration** — multi-provider (Gemini, Claude, OpenAI, Bedrock), session reuse, MCP/UTCP tool calling, re
> L258: Supported providers: **Google Gemini**, **Anthropic Claude**, **OpenAI GPT**, **AWS Bedrock**.

## 星数曲线

```mermaid
xychart-beta
    title "probelabs/visor 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-04 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `19eba88dab04` · [字段定义](../../DATASET.md)*
