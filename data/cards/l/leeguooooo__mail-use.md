# leeguooooo/mail-use

⭐ 48 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leeguooooo/mail-use) · 个人维护 · 中文 README

**给 AI agent 用的邮件 CLI/MCP：跨账户读写管理邮箱**

面向 AI agent 与开发者的邮件操作命令行工具，支持 Gmail、QQ、163/126、Outlook 及任意 IMAP/SMTP 账户。所有命令返回固定结构的 JSON（含 success 与 error_code）；删除/移动/标记/发送默认返回 dry-run 预览，需 --confirm 才生效。内置常驻 daemon 池化 IMAP 连接并同步到本地 SQLite，自称可把连续调用从 25 秒降到 0.83 秒。提供 MCP server（16 个工具）与 Claude Code/Cursor 等技能安装方式。Gmail 走服务端搜索，QQ/163/Outlook 的 TEXT 搜索降级为主题+发件人匹配。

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

- 所有破坏性操作默认 dry-run 预览，--confirm 后才执行
- 固定 JSON 契约：success 字段与固定 error_code 集合
- 常驻 daemon 池化连接 + SQLite 后台同步，多会话共享一个进程
- MCP server 暴露 16 个工具，另有 Apple Mail 双向导入导出

## 适用场景

- 让 agent 代替用户搜索、分类和清理收件箱
- 多邮箱账户统一从命令行读取与发送邮件
- 在 Claude Code / Cursor 中以 MCP 或技能形式接入邮件能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: Part of the `*-use` family — small tools that each give an agent
> L38: - **MCP too.** `mail-use mcp config --json` prints a paste-ready entry; the server
> L250: Mail classification belongs to the calling AI. `mail-use cleanup --limit 50 --json`

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/mail-use 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-27 48 → 2026-12-26 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7b6bf004f810` · [字段定义](../../DATASET.md)*
