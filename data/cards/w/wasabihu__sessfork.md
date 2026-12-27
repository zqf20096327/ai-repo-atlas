# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护

**给 AI 编程代理省 token 的 Rust 浏览器 MCP 服务器**

用 Rust 编写的浏览器 MCP 服务器，面向 Claude Code、Cursor 等 AI 编码工具，提供网页自动化能力。核心机制：按域名白名单将 Chrome/Edge 等浏览器的登录会话（Cookie 与 LocalStorage）fork 为隔离的 Playwright storageState，供代理在后台无头模式使用；通过按需加载的工具包（9 个 pack）压缩 MCP schema 体积，README 自称相比 Playwright MCP 减少 token 与内存占用。提供 npx/Homebrew/uvx 等多种安装方式，本地运行、无云依赖。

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

- 按域名白名单 fork Chrome 登录会话为 0600 storageState，代理后台无头使用
- MCP 工具按 9 个 pack 按需加载，压缩 schema token 体积
- 纯 Rust 实现，零运行时依赖，支持 chrome/canary/brave/edge/arc 浏览器
- 自动检测并接入 8 种 AI 工具的一键安装脚本

## 适用场景

- 让 AI 代理复用我已登录的 GitHub/Linear 会话做后台操作
- 在 Claude Code/Cursor 中以更低 token 消耗进行网页自动化
- 把登录态导出给 agent-browser 或 Crawl4AI 做认证爬取

## 场景标签

`浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: wasabihu/sessfork MCP server
> L37: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L56: claude mcp add sessfork-mcp -- npx -y sessfork-mcp --packs core --dynamic-packs

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-27"]
    y-axis "stars" 33 --> 48
    line [34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-28 34 → 2026-12-27 46（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a40e601b0e4` · [字段定义](../../DATASET.md)*
