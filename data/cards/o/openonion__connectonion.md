# openonion/connectonion

⭐ 1,581 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护 · 中文 README

**给 AI agent 提供统一命令行工具箱，接入邮箱/浏览器/聊天等工具**

ConnectOnion 提供单一命令行 `co`，让 AI agent 通过 shell 调用 Gmail、Outlook、浏览器、文件、聊天应用、GitHub/Linear 等工具，无需为每个工具安装 MCP 服务器或插件。机制上依赖各命令的 --help 页面供 agent 按需发现工具，`co audit` 对帮助页做 CI 校验；写入操作默认预览、需 --yes 确认，凭据留在本地。附带 co rem 本地 Markdown 上下文管理（每日调度目前仅限 macOS）与 Python agent 框架。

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

- 一条 `co` 命令行接入邮件、日历、浏览器、聊天、issue 追踪等多类工具
- agent 通过 --help 按需发现工具，`co audit` 打分并接入 CI 校验帮助页
- co rem 将邮件与编码会话整理为本地链接 Markdown 页面
- 写入操作预览至 --yes 确认，凭据存本地 ~/.co/keys.env 或加密

## 适用场景

- 让 Claude Code/Codex 等 coding agent 直接操作我的邮箱和日历
- 把散落在邮件、聊天、issue 里的项目上下文串起来给 agent 复用
- 夜间自动处理邮件草稿并按审批执行任务
- 在开发机之外的设备上通过在线 Host 访问本地 rem 笔记

## 场景标签

`Agent 框架` `浏览器自动化` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L20: For enterprise internal development and FDE deployments, ConnectOnion is a new architecture that replaces both MCP 
> L388: ConnectOnion is also a Python framework for building your own agents on the
> L283: - **Every agent already has one.** Claude Code, Codex, Cursor and any agent you

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1567 --> 1582
    line [1568, 1569, 1568, 1573, 1574, 1575, 1576, 1578, 1580, 1581, 1581]
```

2026-12-04 1,568 → 2027-01-02 1,581（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `2b8508ba162f` · [字段定义](../../DATASET.md)*
