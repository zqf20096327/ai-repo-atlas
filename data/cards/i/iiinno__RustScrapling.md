# iiinno/RustScrapling

⭐ 136 · Rust · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/iiinno/RustScrapling) · [官网](https://iiinno.github.io/RustScrapling/) · 个人维护

**面向人类与 AI agent 的 Rust 单二进制网页抓取与研究引擎**

以 Rust 重写的 Scrapling v0.5 实现：单二进制 CLI 提供 14 条采集命令，覆盖分层 HTTP/浏览器抓取（HTTP→浏览器→有头自动升级）、CSS/XPath 选择与元素重定位、站点爬取、登录会话保管、后台 daemon（按主机学习抓取层级）与 MCP 服务器（16 个工具）。输出版本化 JSON 或 Markdown，自动清除隐藏 prompt-injection 文本，并为 agent 生成版本匹配的 SKILL.md。提供 Linux/macOS/Windows 安装脚本与预编译包；7 项上游选项不支持，反爬成功率取决于站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 命令合并 CLI，最小 3.31 ms 冷启动的单二进制
- 16 工具 MCP 服务器（stdio/streamable HTTP）与 960 B SKILL.md 生成
- 分层自动升级抓取：Tier 0.5/1.5 快速 HTTP → 浏览器 → 有头
- daemon 按主机上下文 bandit 学习最优抓取层级

## 适用场景

- 让 AI coding agent 通过 MCP 直接抓取网页并读取 Markdown
- 抓取需要应对 WAF 挑战的站点内容
- 把浏览器 XHR/GraphQL 提炼为纯 HTTP API playbook
- 整站带断点续传爬取并导出 NDJSON

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L30: **RustScrapling** (`rustscrapling`, short alias `rscr`) is a single-binary web fetcher, AI research engine, and ext
> L42: |Connect to AI coding agents & MCP clients|`rustscrapling mcp` / `rscr skills get --compact`|Runs the 16 MCP tools 

## 星数曲线

```mermaid
xychart-beta
    title "iiinno/RustScrapling 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 128 --> 137
    line [129, 134, 136]
```

2026-12-17 129 → 2026-12-19 136（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5890f0a5ceed` · [字段定义](../../DATASET.md)*
