# Epistates/turbovault

⭐ 164 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Epistates/turbovault) · 个人维护

**让 AI agent 安全读写 Obsidian 笔记库的 MCP 服务器**

由 Rust 编写的 MCP 服务器与 OFM Markdown 处理 crate 集合，单一二进制、无运行时依赖。为 AI agent 提供 40 余个工具：笔记增删改移（含链接重写）、BM25 搜索、链接图谱分析、相似度、frontmatter SQL 查询、canvas/base/任务/周期笔记读写、质量评分与导出。写入走原子重命名加哈希前置条件或 Git 提交，服务前先增量更新索引以感知外部编辑；破坏性操作在客户端支持时请求用户确认。通过预编译二进制、cargo 或 Docker 分发。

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

- 单一写入路径：原子重命名加哈希前置条件，或每次写入一个 Git 提交
- 服务搜索/图谱/相似度前对比索引增量，可感知 Obsidian、同步客户端与 git pull 的外部编辑
- 40+ 工具覆盖笔记读写、图谱、搜索、SQL、canvas、任务与周期笔记
- 破坏性调用在客户端支持时请求确认，笔记可作为可订阅的 MCP 资源

## 适用场景

- 让 Claude Desktop/Code 等客户端通过 MCP 管理和检索 Obsidian 笔记库
- 在 agent 中对笔记库做全量搜索、图谱与健康度分析
- 批量改写笔记并保证原子性与可回滚审计

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: TurboVault is an MCP server that gives AI agents safe, fast access to Obsidian vaults, and a set of Rust crates for
> L16: - **Built for agents.** Every tool has parameter descriptions, annotations, a typed output schema, paged results an

## 星数曲线

```mermaid
xychart-beta
    title "Epistates/turbovault 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 158 --> 165
    line [159, 161, 160, 161, 162, 163, 164, 164]
```

2026-11-26 159 → 2026-12-25 164（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `faed1cb833d5` · [字段定义](../../DATASET.md)*
