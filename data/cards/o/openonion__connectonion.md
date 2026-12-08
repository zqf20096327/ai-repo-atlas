# openonion/connectonion

⭐ 1,569 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护

**给 AI agent 提供统一命令行工具箱与上下文管理的 CLI harness**

ConnectOnion 提供 `co` 命令行，将邮箱、日历、浏览器、文件、聊天应用、issue 跟踪器等接入同一 CLI，供 Claude Code、Codex、Cursor 等编码 agent 通过 shell 调用；工具通过 `--help` 按需被发现，帮助页说明副作用与示例。co rem 模块在本地生成链接的 Markdown 上下文页并支持每日调度（调度需 macOS）。凭据留在本机，写操作需 `--yes` 确认。另含 Python 框架用于构建自有 agent。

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

- 一条 `co` 命令行接入 Gmail/Outlook、浏览器、文件、聊天应用与 issue 工具
- agent 经 `--help` 按需发现工具，帮助页即提示词，co audit 检查页面合规
- co rem 在本地 Markdown 页中连接邮件与编码会话上下文，支持夜间调度执行
- 凭据留在本机（~/.co/keys.env），敏感写操作需预览确认

## 适用场景

- 让编码 agent 直接读取收件箱、日历并创建 issue
- 将邮件与编码会话上下文沉淀为本地可复用的链接笔记
- 夜间由 agent 起草待回复邮件并执行已批准的任务
- 为任意 CLI 生成面向 agent 可读性的评分报告

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L20:  CLI as your harness. No MCP servers, adapters or glue: a CLI
> L277: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 15 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-08"]
    y-axis "stars" 1501 --> 1575
    line [1507, 1553, 1560, 1561, 1563, 1564, 1565, 1564, 1565, 1567, 1566, 1567, 1568, 1569, 1569]
```

2026-11-08 1,507 → 2026-12-08 1,569（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `69874359b528` · [字段定义](../../DATASET.md)*
