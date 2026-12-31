# openonion/connectonion

⭐ 1,581 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护 · 中文 README

**给 AI agent 的 CLI 工具集：一条 `co` 命令接入邮箱、浏览器与聊天工具**

ConnectOnion 提供单一命令行工具 `co`，让 AI agent 通过 shell 命令访问 Gmail/Outlook、已登录浏览器、文件、聊天应用与其他 agent。核心机制是 agent 通过 `--help` 按需发现工具，帮助页说明命令作用与副作用；凭据留在本机，写入操作需预览确认。支持 pip 安装或 curl 脚本（使用 uv 隔离 Python 环境，需 Python 3.11+）。co rem 模块将邮件与编码会话上下文整理为本地 Markdown 页面；每日调度目前仅支持 macOS。也提供 Python 框架用于构建自己的 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单条命令行 `co` 聚合邮箱、日历、聊天、浏览器、文件等工具
- agent 通过 `--help` 按需发现工具，帮助页即提示词（附 co audit 校验）
- co rem 将邮件与编码会话整理为本地 Markdown 上下文页
- 支持 Claude Code、Codex、Cursor 等编码 agent 直接调用

## 适用场景

- 让编码 agent 读取 Outlook 邮箱或创建 Linear issue
- 用 co rem 汇总邮件与编码会话上下文供后续任务复用
- 在 agent 与聊天应用（Slack/WhatsApp/微信等）之间收发消息
- 通过会话交接把任务交给另一台机器上的 agent 接续处理

## 场景标签

`浏览器自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L7: One command line, `co`, gives your AI agent the accounts and tools it works with:
> L277: a line in its shell, and the output of one is the input of the next.
> L386: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1567 --> 1582
    line [1568, 1569, 1568, 1573, 1574, 1575, 1576, 1578, 1580, 1581]
```

2026-12-02 1,568 → 2026-12-31 1,581（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ff461ba8051d` · [字段定义](../../DATASET.md)*
