# denn-gubsky/loomcycle

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/denn-gubsky/loomcycle) · [官网](https://loomcycle.dev) · 个人维护

**自托管 agent 系统内核：单 Go 二进制承载 agent 循环、记忆与多 LLM 路由**

一个约 80 MB 的 Go 单二进制，自托管的 agent-system kernel：内置 agent 循环、双向时间记忆与实体图谱、文档存储与检索、多 agent 状态机（Teams）、类型化概率 Decision 工具、模型不可见密钥的 Crypto 工具、无痕运行与临时 git 源卷。应用经 HTTP/gRPC/MCP 及 TS/Python 适配器接入；通过配置化的 providers 映射做多厂商路由与降级。支持多副本 HA（Postgres）、OpenTelemetry、部署快照归档，发行渠道含 Homebrew、多架构 Docker 与 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Go 二进制内置 agent 循环、记忆、文档、Teams 状态机与 Decision/Crypto 工具
- 六家 LLM 提供方经统一 Provider 接口的原生 HTTP 路由，无厂商 SDK
- MCP 原生，支持 HTTP/gRPC/MCP 与 TS、Python 适配器接入
- workspace 将 agent 命令放到无凭据的 worker 容器中运行，支持多副本 HA

## 适用场景

- 自托管运行多 agent 工作流并统一管理多厂商 LLM 路由
- 为需要长期记忆与文档检索的 agent 系统提供数据底座
- 在隔离 workspace 中让 agent 编译、测试、浏览网页

## 场景标签

`Agent 记忆` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Integrates however your stack already works.** Your app calls loomcycle over HTTP, gRPC, MCP, the TypeScript adap
> L23: **What makes it different.** Most agent platforms are a library you embed, a hosted service you rent, or a gateway 
> L45: |**Providers**|Anthropic, OpenAI, DeepSeek, Gemini, Ollama (cloud + local) over native HTTP with no vendor SDK, beh

## 星数曲线

```mermaid
xychart-beta
    title "denn-gubsky/loomcycle 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `170abddef8df` · [字段定义](../../DATASET.md)*
