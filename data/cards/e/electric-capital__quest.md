# electric-capital/quest

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/electric-capital/quest) · 组织维护

**面向非工程师的自托管隐私优先 AI Agent 工作台**

自托管的 ChatGPT 风格 Web 应用，用户接入已有的邮件、文档、Slack、金融工具等服务，让 LLM Agent 在其上工作。围绕多 Provider 推理核心，提供共享工作区、定时例程、技能库、Agent 记忆、子 Agent、无外联沙箱脚本运行器，以及凭证、功能门控、模型健康与成本报表的管理面板。安全机制在服务端强制：私有/公共模式互斥、写操作需人工批准、插件化接入上游服务。要求独占的加固主机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LLM Provider 抽象：API key、Vertex AI、OpenRouter 及自托管推理服务器
- 私有/公共模式互斥：无通用 URL 抓取，脚本在无外联 Podman 容器中执行
- 所有对外写操作经 action request，需用户人工批准
- 文件系统发现的插件架构，可接入自有专有服务

## 适用场景

- 让 Agent 处理公司内部的邮件、日历、Slack 等敏感数据
- 团队需要成本报表与凭证管理的自托管 AI 部署
- 定时例程让 Agent 自动处理例行事务
- 非技术成员通过 Web UI 使用 Agent 工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: Quest runs agentic conversations against multiple LLM providers and gives the agent carefully
> L28: LLM provider abstraction makes adding providers and models

## 星数曲线

```mermaid
xychart-beta
    title "electric-capital/quest 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-30", "2026-12-05"]
    y-axis "stars" 78 --> 88
    line [81, 79, 82, 84, 85, 86, 87, 87]
```

2026-11-02 81 → 2026-12-05 87（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d5d557894fce` · [字段定义](../../DATASET.md)*
