# mez-0/vulnify

⭐ 41 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mez-0/vulnify) · 个人维护

**给安全从业者的 CVE 数据管道：聚合成 SQLite 并经 MCP 提供给 AI agent 查询**

从 CVEProject、NVD、CISA KEV、EPSS、OSV 五个上游源摄取并富化 CVE 数据，写入规范化的 SQLite 库（约 20 张表、34 万余条 CVE），带断点续跑的水位线机制；每次 release 附带预构建数据库与预建 FTS5 索引。内置 FastMCP 服务器（stdio）以 8 个工具（CVE 查询、过滤、厂商列举、漏洞利用产物、FTS5 全文检索等）把数据库暴露给 Claude Code、Claude Desktop、Cursor 等 agent 子进程调用，另附约 70 个视图的 Streamlit 探索面板。首次从零构建需数小时，无 NVD API key 时受公共速率限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五源聚合成单一规范化 SQLite 库，release 附带预构建 DB
- FastMCP 服务器提供 8 个工具供 agent 查询，含 FTS5 全文检索
- 水位线+幂等重跑的 resume-safe 管道
- Streamlit 面板约 70 个预建视图

## 适用场景

- 让 Claude Code / Cursor 通过自然语言查询 CVE、KEV、EPSS 数据
- 安全团队自建本地化的漏洞情报数据库
- 通过面板查看严重度分布、KEV 滞后、漏洞利用趋势

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A CVE ingestion and enrichment pipeline that builds a single normalised SQLite
> L142: `vulnify.mcp` exposes the SQLite database to AI agents over the
> L144: server speaking stdio, so agents like Claude Code, Claude Desktop, and

## 星数曲线

```mermaid
xychart-beta
    title "mez-0/vulnify 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-26 38 → 2026-12-25 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f58eaea71b21` · [字段定义](../../DATASET.md)*
