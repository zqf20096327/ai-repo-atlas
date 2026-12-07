# wasabihu/sessfork

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**将 Chrome 登录会话分叉给无头 AI 浏览器的工具**

sessfork 将本机 Chrome/Edge/Brave/Arc 的 Cookies 与 LocalStorage 认证状态快照为 Playwright storageState 文件，并注册后台 sessfork-browser MCP 服务器供 AI 编码代理使用，避免代理连接主 Chrome 实例抢占窗口焦点。核心机制包括：通过 OS 原生 API 内存解密 cookie、解析 LevelDB LocalStorage（含 tombstone 处理）、无锁快照、零运行时依赖（Python 标准库）。另提供约 929 KiB 的 Rust CDP MCP 服务器（sessfork-mcp），宣称在认证 SaaS 操作中减少约 85% token 消耗，可通过 Homebrew 或 install.sh 安装。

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

- 无锁快照 Chrome SQLite Cookies 与 LevelDB LocalStorage，写入 0600 权限的 storageState 文件
- 自动检测 Antigravity/Claude Code/Cursor 等 AI 工具并注册后台 MCP 服务器
- 提供零依赖的纯 Python 实现与可选 Rust CDP MCP 双栈
- 支持 chrome/canary/brave/edge/arc 多浏览器来源与指定 profile

## 适用场景

- 让 AI 代理在不打断当前 Chrome 窗口的情况下使用已登录会话检查 GitHub PR 通知
- 后台汇总 Linear/Notion/Jira 任务
- 为本地 RAG 爬虫提供已认证的浏览器会话

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: **Fork live Chrome auth sessions (Cookies + LocalStorage) into headless AI agent browsers — zero window focus theft
> L21: `sessfork` decouples **your UI viewport** from **browser auth state** in a single command: it takes lock-free snaps

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 42
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-22 5 → 2026-12-07 39（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a86007d041bd` · [字段定义](../../DATASET.md)*
