# vizier-lab/vizier

⭐ 29 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vizier-lab/vizier) · [官网](https://www.vizier.rs/) · 组织维护

**自托管的多 agent 运行时：多模型接入、记忆与多渠道触达**

以单个 Rust 二进制/桌面应用形式分发的自托管多 agent 平台：可同时运行多个 AI agent，每个 agent 配置独立 provider、工具、记忆与身份，通过 Discord、Telegram、REST/WebSocket API 与内置 WebUI 访问；存储采用内嵌 SQLite，无需外部服务。工具经沙箱 Python 解释器调用，记忆为带链接图与语义检索的 markdown 文档束，另有定时反思（Dream cycle）、cron/webhook 触发任务、多用户 JWT/API key 权限体系。提供 Docker、Helm 部署路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 独立 provider、工具、记忆与身份，可并行运行多个
- 接入 models.dev 目录全部 provider，另支持 Ollama、llama.cpp、AWS Bedrock 及 OpenAI/Anthropic 兼容端点
- markdown 记忆束：链接图、语义搜索、版本历史、导入导出
- 沙箱 Python 解释器调用工具，含 MCP、子 agent、agent 互询

## 适用场景

- 在自己服务器上托管带长期记忆的多个 AI agent
- 通过 Discord/Telegram/WebUI 与 agent 交互并管理会话与检查点
- 用 cron/webhook 触发定时或事件驱动的 agent 任务
- 多用户环境下按角色权限共享与管理 agent

## 场景标签

`多智能体` `Agent 记忆` `AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Vizier runs many AI agents at once, each with its own provider, tools, memory and identity, and lets you reach them 
> L15: - **Providers**: every provider in the models.dev catalogue, plus Ollama, llama.cpp, ChatGPT and GitHub Copilot sig
> L17: - **Tools**: the agent works through a sandboxed Python interpreter that calls its tools as functions (shell, web, 

## 星数曲线

```mermaid
xychart-beta
    title "vizier-lab/vizier 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 28 --> 32
    line [31, 29, 29]
```

2026-11-27 31 → 2026-12-26 29（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `600cab3a5215` · [字段定义](../../DATASET.md)*
