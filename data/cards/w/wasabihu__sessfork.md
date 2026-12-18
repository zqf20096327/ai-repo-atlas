# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护

**给 AI agent 用的 Rust 浏览器 MCP：省 token 并复用已登录 Chrome 会话**

以 MCP server 形式接入 Claude Code、Cursor、Codex CLI 等 AI 编码工具的浏览器自动化组件：Mode A 提供预编译 Rust 二进制（通过 npx/Homebrew 分发），经 CDP 连接本地 Chromium 并以精简工具集降低 token 与内存占用；Mode B 的 Python CLI 可将指定域名_allowlist_的 Chrome cookie/localStorage 分叉为 Playwright storageState 供 agent 使用。全部本地运行，README 声称零运行时依赖（CLI 需 Python 3.9+，Rust 二进制零依赖），提供 MIT 许可与安全审计文档。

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

- 两种使用模式：纯 Rust MCP（不触碰 Chrome cookie/Keychain）与可选的域名级会话分叉
- 通过 npx 或 Homebrew 分发预编译二进制（约 2.25 MiB），零运行时依赖
- 支持 chrome/canary/brave/edge/arc 浏览器与多 profile 定向分叉
- install.sh 可自动探测 8 种 AI 工具并注册 MCP server 与 SKILL.md

## 适用场景

- 让 AI agent 在后台以已登录会话检查 GitHub PR 与 CI 状态
- 自动化读取 Linear/Notion/Jira 等需登录的仪表盘
- 为 Crawl4AI 或 agent-browser 提供单域名的已认证会话状态

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Drop-in Rust browser MCP for Claude Code, Cursor & AI agents — 85% fewer tokens & 90% less RAM than Playwright MCP
> L36: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L105: Auto-detects installed AI tools (**Antigravity**, **Claude Code**, **Cursor**, **OpenCode**, **Gemini CLI**, **Wor

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18"]
    y-axis "stars" 1 --> 51
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-22 5 → 2026-12-18 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f1e33bb6a705` · [字段定义](../../DATASET.md)*
