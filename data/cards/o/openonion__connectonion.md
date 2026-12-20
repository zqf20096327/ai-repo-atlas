# openonion/connectonion

⭐ 1,574 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护

**给 AI Agent 提供统一命令行工具的 Agent CLI 运行框架**

以单一命令行 `co` 为载体，将 Gmail/Outlook、Chrome 浏览器、聊天应用、文件、Linear/Slack/Canny 等工具暴露给 Claude Code、Codex、Cursor 等编码 Agent，Agent 通过 `--help` 按需发现工具，无需 MCP server 或插件安装。附带 co rem 模块：把邮件与编码会话上下文整理为本机链接的 Markdown 页面，支持夜间日程与任务代办。同时提供 Python 框架用于构建自定义 Agent。日常定时任务目前要求 macOS。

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

- 单条命令 `co` 聚合邮件、浏览器、聊天、文件与工单工具
- Agent 通过 `--help` 按需发现工具，不占提示词上下文
- co rem 将邮件与编码上下文存为本机 Markdown 页面
- `co audit` 按 Agent 阅读方式为 CLI 帮助页打分

## 适用场景

- 让编码 Agent 直接读写我的 Gmail/Outlook 收件箱
- 跨多个工具检索上下文并生成带来源的回答
- 在本机维护可被 Agent 复用的项目与联系人上下文

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L277: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 1563 --> 1575
    line [1564, 1565, 1567, 1566, 1567, 1568, 1569, 1568, 1573, 1574]
```

2026-11-21 1,564 → 2026-12-20 1,574（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fd70e5161eb9` · [字段定义](../../DATASET.md)*
