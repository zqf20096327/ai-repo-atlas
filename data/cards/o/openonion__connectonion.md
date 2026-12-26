# openonion/connectonion

⭐ 1,576 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护 · 中文 README

**给 AI agent 提供统一 `co` 命令行的工具接入门户**

ConnectOnion 通过单一命令行工具 `co` 让 AI agent 访问 Gmail/Outlook、登录态浏览器、本地文件、聊天应用、工单/业务系统等众多服务；agent 通过 `--help` 按需发现命令，凭据保存在本机，写操作需 `--yes` 预览确认。`co rem` 将邮件与编码会话沉淀为本机链接式 Markdown 上下文页。支持 Claude Code、Codex、Cursor 等 agent 直接调用，亦提供 Python 框架构建自有 agent。安装提供 install.sh 脚本与 pip 两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 `co` 命令行统一接入邮件、日历、聊天、浏览器、工单、业务等多类工具
- agent 通过 `--help` 按需发现命令，工具 schema 不占用上下文
- co rem 在本地以链接式 Markdown 管理跨任务上下文，支持每日调度（目前要求 macOS）
- co audit 对 CLI 帮助页做 agent 适配性评分，接入 CI

## 适用场景

- 让 Claude Code/Codex 等 coding agent 直接收发邮件、查日历、操作工单
- 在本地沉淀邮件与编码会话的上下文供后续任务复用
- 把多个 MCP 服务器统一包装成命令行供 agent 调用
- 为自建 agent 搭建同一套工具接入框架

## 场景标签

`浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L7: One command line, `co`, gives your AI agent the accounts and tools it works with:
> L20: For enterprise internal development and FDE deployments, ConnectOnion is a new architecture that replaces both MCP 
> L376: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 1565 --> 1577
    line [1566, 1567, 1568, 1569, 1568, 1573, 1574, 1575, 1576, 1576]
```

2026-11-27 1,566 → 2026-12-26 1,576（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `714eab08aad4` · [字段定义](../../DATASET.md)*
