# chandshy/mailpouch

⭐ 20 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/chandshy/mailpouch) · [官网](https://www.npmjs.com/package/mailpouch) · 个人维护

**本地 MCP server：让 AI agent 权限受控地访问 Proton Mail 与 IMAP 邮箱**

一个 Node.js/TypeScript 编写的 MCP 服务器，通过 Proton Bridge 的本地 IMAP/SMTP 接口或普通 IMAP，为 AI agent 提供带权限门控与审计日志的邮件工具面：83 个规范工具加 3 个元工具，覆盖读取、发送、草稿、文件夹、搜索、SimpleLogin 别名与 Proton Pass 等。安全机制包括 OAuth 2.1/PKCE、每客户端独立授权（文件夹白名单、IP 固定、速率上限）、默认 read_only 预设、破坏性操作经 MCP elicitation 人工确认、本地 FTS5 全文索引。限制：需 Proton 付费计划与运行中的 Bridge，属非官方第三方工具，README 提示 Proton ToS §2.10 的自动化访问风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 86 个工具分 11 类，含 SimpleLogin 别名与 Proton Pass 可选组
- 默认 read_only，破坏性操作经 MCP elicitation 人工确认，权限升级需人工批准
- 每客户端独立授权：文件夹白名单、IP 固定、per-tool 速率上限、过期与账户绑定
- 本地 FTS5 索引（BM25 排序），搜索词不出本机

## 适用场景

- 让 Claude Desktop 只读总结、搜索、分析加密邮箱
- 人工逐步放行后让 agent 起草并定时发送邮件
- 多账户场景按 account_id 路由邮件操作
- 服务器/容器部署时自托管 HTTP 传输供无头 agent 调用

## 场景标签

 · 领域:邮件/隐私工具

## 证据(README 行号)

> L3: `mailpouch` is an MCP server that gives AI agents a typed, permission-gated, audit-logged tool surface over private-
> L38: Proton Mail encrypts your email end-to-end, which means no third-party API can read it. Proton Bridge solves this b

## 星数曲线

```mermaid
xychart-beta
    title "chandshy/mailpouch 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-25 17 → 2026-12-24 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5b0c7f46fe0d` · [字段定义](../../DATASET.md)*
