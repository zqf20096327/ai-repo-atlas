# sweetcornna/free-search-mcp

⭐ 215 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sweetcornna/free-search-mcp) · [官网](https://github.com/ymylive/free-search-mcp) · 个人维护

**无需 API key 的本地 MCP 搜索服务器：供 LLM 客户端联网检索**

Rust 编写的 Model Context Protocol 服务器，暴露 search/exec/ask 三个工具，聚合 600+ 网页、学术与专业数据源，支持 DuckDuckGo 等免登录引擎、ScholarlyWork 学术子系统（引文图、撤稿核查、OA 全文）、本地 PDF/Office 文档解析与 FTS5 缓存。单二进制、本地优先，不需 API key、Python 运行时或 Chromium；可经 Claude Code/Codex/Antigravity 插件、uvx、独立二进制或 Docker 部署，answer agent 后端默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个工具（search/exec/ask）覆盖 600+ 数据源，schema ≤6.8KB
- 内置学术子系统：引文图、Retraction Watch 撤稿核查、合法 OA 全文、hayagriva 引文
- exec 工具提供沙箱化 ES2020 JavaScript 与 web/scholar/doc/cache/catalog 等 Host API
- 单二进制本地运行，无需 API key、Python 或 Chromium

## 适用场景

- 给 Claude Code/Codex 等 MCP 客户端接入免 key 的网页与学术搜索
- 在沙箱脚本中并行抓取网页并解析 PDF/DOCX 等本地文档
- 核查论文撤稿状态并获取合法开放获取全文

## 场景标签

`文档解析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: `free-search-mcp` 1.2 is a single-binary, local-first Rust Model Context
> L13: **3 tools** (`search`, `exec`, and `ask`, ≤ 6,800 B `tools/list`) over

## 星数曲线

```mermaid
xychart-beta
    title "sweetcornna/free-search-mcp 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 192 --> 217
    line [194, 195, 197, 200, 201, 202, 203, 206, 207, 208, 209, 210, 211, 214, 215, 215]
```

2026-12-04 194 → 2027-01-02 215（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `898e2ed479ce` · [字段定义](../../DATASET.md)*
