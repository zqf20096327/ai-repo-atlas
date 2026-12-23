# open-assistant-org/open-assistant

⭐ 21 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/open-assistant-org/open-assistant) · [官网](https://open-assistant.org) · 组织维护

**自托管的个人 AI 助手：把邮件日历文件笔记接入一个对话界面**

以单 Docker 容器运行的自托管 AI 助手，将 LLM 接入用户的邮件、日历、文件、笔记与消息服务。架构分三层：协调 agent 接收请求并分派给 10 个内置专业 agent（研究、写作、文件、浏览等），agent 调用 165+ 工具完成操作；支持自定义 agent、远程 MCP 服务器接入与定时任务。产出以可回访的 HTML artifact 形式保存。单用户设计，凭据以 Fernet 加密存储，数据不出本机。Python 3.11+ 与 FastAPI 实现，Web UI 之外支持 WhatsApp/Slack 双向消息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协调 agent + 10 个内置专业 agent + 165+ 可拖拽分配的工具
- 接入 Gmail/Outlook、日历、OneDrive/Nextcloud、Notion、WhatsApp/Slack 等服务
- 支持远程 MCP 服务器与自定义 agent 扩展
- 单容器自托管，凭据 Fernet 加密，定时任务运行

## 适用场景

- 在自己的服务器上用对话界面统一处理邮件、日程与文件
- 让助手定时执行任务并整理摘要在睡眠期间发生的事
- 通过 MCP 服务器接入自有工具扩展助手能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: Most AI chatbots only talk. Open Assistant runs as a single Docker container and plugs your LLM into your **email, 
> L135: One container, three layers: a coordinator agent understands your request and delegates to specialist agents, whic

## 星数曲线

```mermaid
xychart-beta
    title "open-assistant-org/open-assistant 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-23"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-24 19 → 2026-12-23 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f1d850a2d43f` · [字段定义](../../DATASET.md)*
