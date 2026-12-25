# jamiezigelbaum/Olympus

⭐ 19 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jamiezigelbaum/Olympus) · [官网](https://olympusplugin.ai) · 个人维护

**本地优先的个人记忆引擎，为 AI 应用提供隐私门控数据访问**

在用户电脑上运行本地引擎，将邮箱、文件、笔记、消息等来源索引到单一 SQLite 存储，通过 MCP 服务器与 OpenClaw 插件向 ChatGPT、Claude 等 AI 应用提供 list/search/read/answer 工具。每条数据按内容自动判为 Internal/Confidential/Secret 三级，Confidential 需审批门控，Secret（密码、API key）正文被清空且永不上送。支持 11 个内置连接器、passkey 保护的本地仪表盘、AES-256-GCM 加密凭据与本地审计日志，MIT 许可，运行于 macOS 13+ 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条数据的 Internal/Confidential/Secret 三级隐私门控与审批机制
- 11 个内置连接器（Gmail、Google Drive、Dropbox、Telegram、WhatsApp 等）加用户自定义连接器套件
- olympus_answer 基于配置的安全模型生成带引用的综合回答
- 无网络提取沙箱、passkey 本地仪表盘、AES-256-GCM 加密凭据存储

## 适用场景

- 让多个 AI 应用访问我的邮件、笔记与聊天记录而不泄露机密内容
- 把 Gmail、Google Drive、Telegram 等来源统一索引到本地可搜索的记忆库
- 确保密码和 API key 类条目永不被发送给 AI 模型
- 通过本地仪表盘审查并修改每条数据的隐私级别

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Olympus 2.0 is a local-first memory engine and OpenClaw/MCP plugin that keeps your email, files, notes, and messages
> L15: Frontier AI models are capable, but handing them raw access to every mailbox, chat, and document puts your whole li

## 星数曲线

```mermaid
xychart-beta
    title "jamiezigelbaum/Olympus 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c2d869aa36ba` · [字段定义](../../DATASET.md)*
