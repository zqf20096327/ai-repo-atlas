# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护 · 中文 README

**Rust 浏览器 MCP 服务器：为 AI agent 提供低开销浏览器自动化**

以 MCP 服务器形式为 Claude Code、Cursor 等 AI 编码工具提供浏览器自动化能力：Mode A 为预编译 Rust 二进制的纯浏览器 MCP，通过按需加载的工具包（--packs/--dynamic-packs）压缩 schema 与页面 token；Mode B 附带 Python CLI，可按域名白名单从本地 Chrome/Edge/Brave/Arc 派生登录会话为 0600 Playwright storageState，支持 cookie 与 localStorage 双层认证。100% 本地运行，README 自述零云、零遥测。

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

- 27 个 MCP 工具划分为 9 个按需加载 Tool Pack 以压缩 schema 与 token
- 域名白名单的 Chrome 会话派生，输出 0600 Playwright storageState
- 纯 Python 标准库实现（>=3.9），含 LevelDB SSTable/WAL 与 Snappy 解析
- 提供 uvx/uv/Homebrew/npx 与自动配置 8 个 AI 工具的安装脚本

## 适用场景

- 让 AI agent 使用已登录会话在后台检查 GitHub PR 与 CI 状态
- 汇总 Linear/Notion/Jira 中的待办与阻塞项
- 为本地 RAG 抓取提供带认证的 Crawl4AI 爬取会话

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Drop-in Rust browser MCP for Claude Code, Cursor & AI agents — 85% fewer tokens & 90% less RAM than Playwright MCP
> L31: claude mcp add sessfork-mcp -- npx -y sessfork-mcp --packs core --dynamic-packs
> L41: - **L2 Orthogonal MCP Capability Packs & On-Demand Loading (`--packs` / `--deny-packs` / `--dynamic-packs`):** Part

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2027-01-01"]
    y-axis "stars" 36 --> 48
    line [37, 38, 39, 46, 47, 46, 46]
```

2026-12-03 37 → 2027-01-01 46（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b61da9b0d001` · [字段定义](../../DATASET.md)*
