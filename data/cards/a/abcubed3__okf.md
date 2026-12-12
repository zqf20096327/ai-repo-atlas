# abcubed3/okf

⭐ 10 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/abcubed3/okf) · 个人维护

**为 AI agent 提供经验证的 Markdown 知识图的 Go CLI 工具**

OKF-go 是 Open Knowledge Format（OKF）规范的单二进制 Go CLI 与 SDK：以带 YAML frontmatter 的 Markdown 文件存储 schema、指标、API 与 runbook，支持从 PostgreSQL、MySQL、BigQuery、OpenAPI、Protobuf、Git 等来源采集元数据生成概念文件；提供链接与元数据校验、token 预算内的上下文组装（BFS 图遍历）、MCP 服务器、SKILL.md 编译、Gemini 问答、HTML 文档门户与 JSON-LD 导出。本地命令默认不发送遥测，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Postgres/MySQL/BigQuery/BigQuery/Spanner/OpenAPI/Protobuf/Git/Web 采集元数据生成概念文件
- token/字符预算内的 BFS 图上下文组装（okf assemble）
- 内嵌 MCP 服务器（stdio/HTTP）与 SKILL.md Agent Skill 编译器
- 追踪来源、验证状态、新鲜度与生命周期等信任信号（OKF v0.3）

## 适用场景

- 把数据库 schema 与内部文档整理成 Git 友好的知识库供 agent 使用
- 通过 MCP 将知识束接入 Claude Desktop/Cursor 等客户端
- 在 CI 中校验文档链接与元数据防止过期
- 为 LLM 组装限定大小的图上下文

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: - **Ready for AI Agents:** Serve bundles over **MCP** (`okf mcp`), compile **Agent Skills** (`okf skill`), assemble
> L134: |`pkg/server/mcp`|Embeddable Model Context Protocol (MCP) server over stdio and HTTP with live `fsnotify` reload|

## 星数曲线

```mermaid
xychart-beta
    title "abcubed3/okf 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `57cb0771525e` · [字段定义](../../DATASET.md)*
