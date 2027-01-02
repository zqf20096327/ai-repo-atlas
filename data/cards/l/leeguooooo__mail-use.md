# leeguooooo/mail-use

⭐ 48 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leeguooooo/mail-use) · 个人维护 · 中文 README

**给 AI agent 用的邮件 CLI/MCP：读写检索 Gmail/QQ/163 等**

面向 AI agent 的命令行邮件工具，覆盖账户管理、搜索、读取、发送、移动、标记、删除，支持 Gmail、QQ、163、iCloud 及任意 IMAP+SMTP 邮箱。所有响应输出带固定错误码的 JSON，破坏性操作默认 dry-run、需 --confirm 确认；--format compact 压缩输出以节省 token。内置持久化守护进程，连接池化并同步到本地 SQLite，CLI 调用从秒级降至亚秒级。另可输出 MCP 配置（16 个工具）与 Claude Code/Cursor 技能。不分发 npm 包，仅提供 GitHub Release 预编译二进制（macOS/Linux），支持 sha256 校验与升级回滚；不支持 Outlook/Hotmail/Microsoft 365。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定 JSON 契约：success 布尔与固定 error_code 集合
- 破坏性操作默认 dry-run 预览，需 --confirm 才生效
- 守护进程连接池 + SQLite 本地同步，5 次 list 从 25s 降至 0.83s
- --format compact 压缩每封邮件至 10 个字段以控制 token 开销

## 适用场景

- 让 Claude Code/Cursor 等 agent 读取、检索并整理多账户邮箱
- 以 dry-run 预览方式安全地代用户发送和清理邮件
- 通过 MCP server 把邮件能力接入桌面 AI 客户端
- 在 Apple Mail 与 agent 之间单向同步账户配置

## 场景标签

 · 领域:开发者工具/AI agent 邮件接入

## 证据(README 行号)

> L16: Part of the `*-use` family — small tools that each give an agent
> L38: - **MCP too.** `mail-use mcp config --json` prints a paste-ready entry; the server
> L44: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/mail-use 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-03 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `79376766c227` · [字段定义](../../DATASET.md)*
