# openonion/connectonion

⭐ 1,576 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护 · 中文 README

**给 AI agent 的 CLI 工具集：一条命令接入邮件、浏览器与聊天工具**

ConnectOnion 提供命令行工具 `co`，把 Gmail/Outlook、Chrome 浏览器、聊天应用、文件、问题跟踪等工具以子命令形式暴露给 agent；agent 通过 `--help` 按需发现命令，凭据保存在本机，写入类命令需预览确认。附带 co rem 子系统，把邮件与编码会话整理成本地链接 Markdown 页面供 agent 复用，并提供 Python 框架用于构建自有 agent。日调度目前要求 macOS。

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

- 单条命令行 `co` 覆盖邮件、日历、聊天、社交、浏览器、文件等工具组
- agent 通过 `--help` 按需发现命令，help 页含读写影响标注与示例
- co rem 将邮件与编码会话整理为本地 Markdown 上下文页
- 支持 Claude Code、Codex、Cursor 等编码 agent 直接调用，并提供 skills 链接

## 适用场景

- 让编码 agent 读取并回复 Outlook/Gmail 邮件
- 用自然语言驱动的 agent 检索 Slack 消息、创建 Linear issue
- 把多个来源的工作上下文整理为本地笔记供后续任务复用

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L385: ConnectOnion is also a Python framework for building your own agents on the
> L7: One command line, `co`, gives your AI agent the accounts and tools it works with:

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 1565 --> 1577
    line [1566, 1567, 1568, 1569, 1568, 1573, 1574, 1575, 1576, 1576]
```

2026-11-28 1,566 → 2026-12-27 1,576（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `02101820ba07` · [字段定义](../../DATASET.md)*
