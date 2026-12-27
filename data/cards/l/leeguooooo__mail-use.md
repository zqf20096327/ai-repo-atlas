# leeguooooo/mail-use

⭐ 48 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/leeguooooo/mail-use) · 个人维护 · 中文 README

**给 AI agent 用的邮件 CLI/MCP：读取、搜索、发送与整理邮箱**

命令行与 MCP 服务器工具，让 agent 通过统一 JSON 接口操作 Gmail、QQ、163、Outlook 及任意 IMAP/SMTP 邮箱。写操作（发送/移动/标记/删除）默认 dry-run 预览，需 `--confirm` 才生效；响应带固定错误码契约与缓存新鲜度字段。常驻 daemon 池化 IMAP 连接并同步到本地 SQLite，将连续列表调用从 25s 降至 0.83s。通过 GitHub Release 预编译二进制分发（sha256 校验），无 npm 包。README 注明分类逻辑由调用方 AI 承担，本工具不做分类决策。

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

- 写操作默认 dry-run 预览，`--confirm` 才执行
- MCP server 暴露 16 个工具，`mail-use mcp config --json` 输出即贴即用配置
- 常驻 daemon 连接池 + 本地 SQLite 缓存，5 次连续 `email list` 从 25s 到 0.83s
- compact 格式将每封邮件投影为 10 个字段以节省 token

## 适用场景

- 让 agent 跨多个邮箱搜索、阅读并按指令整理邮件
- 在 agent 工作流中安全执行邮件发送/删除（先预览再确认）
- 通过 Claude Desktop / Cursor 等 MCP 客户端接入邮箱操作
- 从 Apple Mail 导入/导出邮箱配置，双端共用一套账户

## 场景标签

 · 领域:开发者工具/agent 工具链

## 证据(README 行号)

> L16: Part of the `*-use` family — small tools that each give an agent
> L38: - **MCP too.** `mail-use mcp config --json` prints a paste-ready entry; the server
> L250: Mail classification belongs to the calling AI. `mail-use cleanup --limit 50 --json`

## 星数曲线

```mermaid
xychart-beta
    title "leeguooooo/mail-use 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-28 48 → 2026-12-27 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e1d195511048` · [字段定义](../../DATASET.md)*
