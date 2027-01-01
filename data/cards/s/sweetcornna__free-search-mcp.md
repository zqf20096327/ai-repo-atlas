# sweetcornna/free-search-mcp

⭐ 215 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sweetcornna/free-search-mcp) · [官网](https://github.com/ymylive/free-search-mcp) · 个人维护

**免 API key 的本地 MCP 服务器：为 AI 客户端提供网页搜索与文档读取**

单个二进制的 Rust MCP 服务器，无需 API key 与注册，向 Claude Code、Codex、Antigravity 等 MCP 客户端暴露 search、exec、ask 三个工具，聚合 500+ 网络、学术与专业来源，含学术子系统（引文图、撤稿检查、OA 全文）、本地文档解析（PDF/DOCX 等）、FTS5 缓存与可选 answer agent 后端。默认搜索池免 key，可选 ChatGPT 登录通道；支持 uvx、插件、独立二进制、Docker 部署。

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

- 3 个工具（search/exec/ask）覆盖 500+ 网页、学术与专业来源
- 学术子系统：引文图、Retraction Watch 撤稿检查、合法 OA 全文获取、hayagriva 离线引用
- exec 沙箱运行 ES2020 JavaScript（QuickJS-NG，无文件/环境变量/套接字），支持 Promise.all 并行抓取
- Rust 单二进制：冷启动 ≤15ms、内存 ≤15MB、Docker 镜像约 25MB

## 适用场景

- 给 Claude Code 等客户端接入免 key 的网页与学术搜索
- 在一个 exec 调用中并行抓取页面并读取 PDF/Office 文档
- 核查论文元数据、引用关系与撤稿状态
- 通过 CLI 在 shell 中直接执行带来源的快速查询

## 场景标签

`文档解析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L11: `free-search-mcp` 1.1 is a single-binary, local-first Rust Model Context
> L85: |`ask(question, freshness?, lang?, domains?, mode?, max_tokens?)`|Quick one-call lookup with no code (`mode`: `"aut
> L140: |**Any other MCP client**|stdio command `uvx free-search-mcp` (or local `~/.local/bin/free-search-mcp` / `search-m

## 星数曲线

```mermaid
xychart-beta
    title "sweetcornna/free-search-mcp 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 191 --> 217
    line [193, 194, 195, 197, 200, 201, 202, 203, 206, 207, 208, 209, 210, 211, 214, 215]
```

2026-12-03 193 → 2027-01-01 215（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `cc5cb7e04c53` · [字段定义](../../DATASET.md)*
