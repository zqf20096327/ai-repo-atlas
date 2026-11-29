# electric-capital/quest

⭐ 86 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/electric-capital/quest) · 组织维护

**自托管隐私优先的 AI agent 工作台：让非工程师安全运行 LLM agent**

Quest 是一个自托管的 ChatGPT 风格 Web 应用：用户连接邮箱、文档、Slack 等已有服务，通过 per-user OAuth 或 API key 让 LLM agent 在其上工作，面向处理敏感数据的非技术用户。核心机制包括 private/public 模式互斥（私有没有公网出口、公共无内部资源）、写操作需人工批准的 action request 卡片、无网络出口的 Podman 脚本沙箱、插件架构接入上游服务，以及凭据、模型健康与成本报告的管理面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- private/public 模式互斥，保证敏感数据与开放网络通道不同时存在
- 写操作走 action request 人工批准卡，带 diff 预览
- 脚本在无网络出口的临时 Podman 容器中执行
- 插件目录式接入上游服务，含 GitHub/Twitter 参考插件

## 适用场景

- 让 agent 基于团队邮件、文档、Slack 数据工作而不外泄
- 非工程团队成员通过 Web UI 配置并使用 AI agent
- 需要人工审批 agent 对外写操作的场景
- 自托管部署一个面向内部用户的 LLM agent 平台

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted AI agent workbench: a ChatGPT-style web app where people connect the services they
> L17: Quest runs agentic conversations against multiple LLM providers and gives the agent carefully
> L74: Everything happens in the web UI: OAuth connect buttons in Settings, approval cards instead of

## 星数曲线

```mermaid
xychart-beta
    title "electric-capital/quest 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-29"]
    y-axis "stars" 78 --> 87
    line [79, 80, 81, 79, 82, 84, 85, 86, 86]
```

2026-10-27 79 → 2026-11-29 86（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6a8aace1013c` · [字段定义](../../DATASET.md)*
