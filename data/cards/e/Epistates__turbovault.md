# Epistates/turbovault

⭐ 162 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Epistates/turbovault) · 个人维护

**让 AI agent 安全读写 Obsidian 笔记库的 MCP 服务器与 Rust SDK**

TurboVault 以单个二进制形式提供 MCP 服务器与一组 Rust crates：AI agent 可通过注册的 vault 对 Obsidian 笔记执行读取、写入、编辑、移动等操作，写入走原子重命名加哈希前置条件的统一路径，Git 后端可逐次提交。服务前先比对增量索引，外部编辑可被感知。提供全文搜索、链接图分析、相似度、vault 健康评分、canvas、任务与周期笔记、frontmatter SQL 等约 50 个工具，笔记作为可订阅的 MCP 资源暴露，破坏性操作支持客户端确认。面向使用 Claude Desktop/Claude Code 等客户端管理知识库的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一写入路径：原子重命名+哈希前置条件，或 Git 逐次提交
- 增量索引：服务前比对变更，覆盖网络/云同步 vault
- 约 50 个知识工具：BM25 搜索、链接图、相似度、健康评分、frontmatter SQL
- 破坏性操作在客户端支持时请求用户确认

## 适用场景

- 让 Claude Desktop 或 Claude Code 读写和管理我的 Obsidian 笔记库
- 对 vault 做全文搜索、链接图分析与健康检查
- 自动修复断链、重命名笔记并同步改写引用

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: TurboVault is an MCP server that gives AI agents safe, fast access to Obsidian vaults, and a set of Rust crates for
> L16: - **Built for agents.** Every tool has parameter descriptions, annotations, a typed output schema, paged results an

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/turbovault 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-23", "2026-11-27", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-16"]
    y-axis "stars" 157 --> 163
    line [158, 159, 161, 160, 161, 162, 162]
```

2026-11-17 158 → 2026-12-16 162（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b88d30985dcf` · [字段定义](../../DATASET.md)*
