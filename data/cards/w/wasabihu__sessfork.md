# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**给 AI 编码代理用的 Rust 浏览器 MCP，省 token 并分叉 Chrome 登录会话**

以 MCP server 形式向 Claude Code、Cursor 等 AI 编码工具提供浏览器自动化能力：纯 Rust 实现的 CDP 客户端将 27 个工具划分为 9 个按需加载的 Tool Pack 以压缩 schema token 占用，可替换 @playwright/mcp 接入任意本地 Chromium CDP 端口。另一模式按域名白名单将本机 Chrome 的 Cookie 与 LocalStorage 分叉为 0600 权限的 Playwright storageState，供代理在已登录会话下后台执行任务；自带安全审计套件（53/53）与安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP schema 按需加载（--packs/--dynamic-packs），启动体积约 5KB
- 按域名白名单分叉 Chrome Cookie/LocalStorage 为 Playwright storageState，后台无焦点抢占运行
- 纯 Rust 单二进制约 2.67 MiB，运行时零依赖；Python CLI 仅用标准库
- 提供 macOS Keychain 读取、LevelDB LocalStorage 解析与同源 Site Memory

## 适用场景

- 让 Claude Code/Cursor 在不重登录的情况下检查 GitHub 通知与 PR 状态
- 后台读取 Linear/Notion/Jira 任务做摘要而不打断当前浏览器窗口
- 把已登录会话喂给 agent-browser 或 Crawl4AI 做认证后的抓取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Drop-in Rust browser MCP for Claude Code, Cursor & AI agents — 85% fewer tokens & 90% less RAM than Playwright MCP
> L36: > **Two independent ways to use `sessfork` — 100% local, zero cloud, zero telemetry, `53/53` adversarial security c
> L42: - **L2 Orthogonal MCP Capability Packs & On-Demand Loading (`--packs` / `--deny-packs` / `--dynamic-packs`):** Part

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 1 --> 51
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-24 5 → 2026-12-23 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0784ba4ccdbf` · [字段定义](../../DATASET.md)*
