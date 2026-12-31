# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**为 Claude Code 等 AI agent 提供低 token 浏览器自动化的 Rust MCP 服务器**

Rust 实现的浏览器 MCP 服务器，面向 Claude Code、Cursor 等 AI 编码工具。提供两种使用方式：作为 @playwright/mcp 的接入式替换，通过 MCP 能力包按需加载缩减 schema 体积；或将指定域名 Chrome 登录会话（cookies + localStorage）fork 成 0600 权限的 Playwright storageState，供 agent 在后台无头浏览器中使用已登录会话。README 声明 100% 本地运行、零遥测，附安全审计文档。Python CLI 为标准库实现，Rust 二进制约 2.67 MiB 且零运行时依赖。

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

- 27 个 MCP 工具划分为 9 个能力包，--packs core 按需加载缩减 schema
- 域名白名单 Chrome 会话 fork，输出 0600 Playwright storageState
- 支持 cookies 与 localStorage 双层认证解析（SQLite + LevelDB）
- 提供 uvx/uv/npx/Homebrew/一键安装脚本多种安装途径

## 适用场景

- 让 AI agent 用我已登录的 GitHub/Linear 会话后台检查通知与任务
- 在不用浏览器抢焦点的情况下让 agent 自动化网页操作
- 把已登录会话喂给 Crawl4AI 做免登录爬取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Drop-in Rust browser MCP for Claude Code, Cursor & AI agents — 85% fewer tokens & 90% less RAM than Playwright MCP
> L37: > 1. **Pure Rust Browser MCP only *(never touches Chrome cookies or OS Keychain)*:** Use `sessfork-mcp` as a drop-i
> L51: Want `-85%` tokens and `-90%` RAM in Claude Code, Cursor, or Codex CLI right now? Run the prebuilt, SHA-256 verifie

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-31"]
    y-axis "stars" 35 --> 48
    line [36, 37, 38, 39, 46, 47, 46, 46]
```

2026-12-02 36 → 2026-12-31 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b1e20ca2d337` · [字段定义](../../DATASET.md)*
