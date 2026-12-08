# wasabihu/sessfork

⭐ 39 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**将已登录 Chrome 会话分叉给无头 AI 代理浏览器，避免窗口被抢焦点**

读取正在运行的 Chromium SQLite Cookies 库与 LevelDB LocalStorage，通过操作系统原生 API 在内存中解密 cookie，生成 Playwright storageState 文件，并注册后台 MCP 服务器（sessfork-browser），使 AI 编码代理（Antigravity、Claude Code、Cursor 等）以无头浏览器复用登录态，不切换或占用主 Chrome 窗口。纯 Python 标准库实现（>=3.9），零运行时依赖；另提供可选 Rust CDP MCP 服务器、Profile Vaults、本地 serve-api 与两阶段人工接管流程。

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

- 无锁快照 Cookies（SQLite）与 LocalStorage（LevelDB），内存中解密生成 0600 storageState
- 自动检测并注册到 Antigravity、Claude Code、Cursor 等 AI 工具，安装 SKILL.md
- 可选约 1.18 MiB 纯 Rust CDP MCP 服务器（20 个工具），零 Node.js/TCP 端口
- 命名 Profile Vaults、每上下文代理与模拟配置、2 阶段人工接管（browser_handoff）

## 适用场景

- 让 AI 代理在后台以我的登录态检查 GitHub PR 与通知
- 分叉 Linear/Notion/Jira 会话由代理汇总任务
- 无需重新登录即可将已认证会话交给爬虫抓取

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L21: `sessfork` decouples **your UI viewport** from **browser auth state** in a single command: it takes lock-free snaps
> L43: Auto-detects installed AI tools (**Antigravity**, **Claude Code**, **Cursor**, **OpenCode**, **Gemini CLI**, **Work
> L160: - **One-Command Auto-Wiring**: `sessfork <domain>` and `sessfork --setup` auto-detect Antigravity, Claude Code, an

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 42
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-22 5 → 2026-12-08 39（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `55b6ed472d96` · [字段定义](../../DATASET.md)*
