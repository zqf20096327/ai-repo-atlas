# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**给 Claude Code/Cursor 等 AI 代理用的 Rust 浏览器 MCP 服务器**

以 Rust 编写的浏览器 MCP 服务器，通过 CDP 接入本地 Chromium/Chrome，向 Claude Code、Cursor 等 AI 代理提供 27 个浏览器操作工具，并按 9 个 Tool Pack 按需加载以降低 schema token 占用；另提供可选的 Chrome 会话分叉功能，按域名白名单把登录态导出为 0600 权限的 Playwright storageState，避免代理接触完整浏览器配置。支持 npx、Homebrew、uvx/uv 及自动安装脚本。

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

- 27 个工具按 9 个 Tool Pack 拆分，--packs 按需加载降低 token 占用
- 按域名白名单分叉 Chrome 登录态为 Playwright storageState（--no-cookies 可跳过 Keychain）
- 支持 chrome/canary/brave/edge/arc 浏览器与多 profile 定位
- 一键安装脚本自动检测并注册 8 种 AI 工具的 MCP 配置

## 适用场景

- 让 AI 代理在后台使用我已登录的 GitHub/Linear 会话检查 PR 与任务
- 给代理只开放指定域名的登录态而不交出整个 Chrome 配置
- 把登录会话导出给 agent-browser 或 crawl4ai 做带认证的抓取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: wasabihu/sessfork MCP server
> L37: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L42: - **L2 Orthogonal MCP Capability Packs & On-Demand Loading (`--packs` / `--deny-packs` / `--dynamic-packs`):** Part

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bf48740395c9` · [字段定义](../../DATASET.md)*
