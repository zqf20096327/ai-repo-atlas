# hskl18/boring-agent-memory

⭐ 16 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/hskl18/boring-agent-memory) · 个人维护

**为 AI agent 提供基于 BM25 的本地文件记忆检索库**

对用户指定的可信文件（文档、runbook、bug 日志、ADR 等）建 SQLite FTS5 索引，通过 CLI、Python API 或 JSON-lines stdio 提供 BM25 检索，返回源文件路径、行区间与片段引用，并要求 agent 读取引用文件后再行动。索引更新采用哈希比对，bam inspect 可检测索引与文件是否一致。无需托管服务、嵌入 API、向量数据库或账户。索引仅是召回缓存而非事实来源。当前为 alpha 状态，CLI/API 与索引 schema 在 1.0 前可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 BM25 检索，返回源路径、行区间与片段引用
- bam inspect 基于内容哈希检测索引与源文件是否一致
- 提供 --strict 模式：无匹配文件时拒绝返回结果
- 含 secret 路径跳过与常见 secret 模式脱敏

## 适用场景

- 让 agent 在我指定的可信文档中检索 runbook 与操作规程
- 希望记忆检索全程本地运行、不发送数据到外部服务
- 需要每次检索结果都能定位到具体文件和行

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Local BM25 recall over the files your agent already trusts, with line citations and a check that each source still m
> L87: Other processes can use `bam serve --stdio`, which speaks JSON lines. See the CLI reference.
> L93:  Trusted files go through ingest (include globs, path filters, secret redaction) and chunking (heading-aware for Ma

## 星数曲线

```mermaid
xychart-beta
    title "hskl18/boring-agent-memory 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [20, 16, 16]
```

2026-12-03 20 → 2027-01-02 16（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8c5c9a23566e` · [字段定义](../../DATASET.md)*
