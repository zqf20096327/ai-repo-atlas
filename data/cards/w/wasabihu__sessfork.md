# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**给 AI 编码代理省 token 的 Rust 浏览器 MCP 与 Chrome 会话分叉工具**

提供两种使用方式：一是纯 Rust 实现的浏览器 MCP 服务器（sessfork-mcp），可作为 @playwright/mcp 的替换接入 Claude Code、Cursor 等代理，通过 --toolset core 缩减工具 schema、差分同步等方式降低 token 与内存占用；二是 Chrome 会话分叉（sessfork CLI），按域名白名单将 Cookie 与 LocalStorage 提取为 Playwright storageState（0600），供代理复用已登录会话。本地运行、无云端遥测，README 提供安全审计报告与基准数据。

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

- 纯 Rust 浏览器 MCP，通过 npx/Homebrew 分发，零运行时依赖
- 按域名白名单分叉 Chrome/Edge/Brave/Arc 登录会话为 Playwright storageState
- 同源站点过程记忆（~/.sessfork/sites）自动自愈 UI 变动
- 128 步 Flight Recorder、--guard-destructive 破坏性操作门与人工交接工具

## 适用场景

- 让 AI 代理后台访问我已登录的 GitHub/Linear/Notion 而不抢占 Chrome 窗口
- 给代理喂单域登录态做认证后的爬取或 RAG 数据抓取
- 在 Claude Code/Cursor 中用更低 token 消耗做网页自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L105: Auto-detects installed AI tools (**Antigravity**, **Claude Code**, **Cursor**, **OpenCode**, **Gemini CLI**, **Wor

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19"]
    y-axis "stars" 1 --> 51
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-22 5 → 2026-12-19 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1d41793a7531` · [字段定义](../../DATASET.md)*
