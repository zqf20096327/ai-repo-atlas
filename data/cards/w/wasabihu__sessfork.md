# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**为 AI 编码代理提供省 token 的 Rust 浏览器 MCP 与 Chrome 会话分叉**

Rust 编写的浏览器 MCP 服务器与 CLI 工具，面向 Claude Code、Cursor 等 AI 编码代理。两种使用方式：一是作为 @playwright/mcp 的替代 MCP，通过 CDP 连接本地 Chromium，提供压缩 schema 与差分同步以降低 token 与内存占用；二是按域名白名单把 Chrome 登录会话（Cookies+LocalStorage）分叉为 0600 权限的 Playwright storageState，供代理后台使用，不抢窗口焦点。提供站点程序化记忆、飞行记录器、破坏性操作防护等机制。100% 本地运行，依赖 Python 3.9+（CLI），Rust MCP 零运行时依赖。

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

- 作为 drop-in MCP 接入 Claude Code/Cursor/Windsurf 等 8 类 AI 工具
- 域名白名单 Chrome 会话分叉，输出 0600 Playwright storageState
- Zero-LLM 站点程序化记忆（SitePlaybook）自愈 UI 变动
- 128 步飞行记录器与 --guard-destructive 破坏性操作防护

## 适用场景

- 让 AI 代理后台静默检查 GitHub PR 与 CI 状态而不干扰当前窗口
- 代理代查 Linear/Notion/Jira 等已登录站点的任务
- 把已登录会话状态喂给 agent-browser 或 Crawl4AI 做带认证的抓取
- 为 SPA/JWT 应用做无 Keychain 弹窗的本地会话复用

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Drop-in Rust browser MCP for Claude Code, Cursor & AI agents — 85% fewer tokens & 90% less RAM than Playwright MCP
> L37: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L106: Auto-detects installed AI tools (**Antigravity**, **Claude Code**, **Cursor**, **OpenCode**, **Gemini CLI**, **Wor

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 1 --> 51
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-22 5 → 2026-12-21 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ca42fd161bd9` · [字段定义](../../DATASET.md)*
