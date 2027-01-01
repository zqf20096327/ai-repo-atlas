# Ikalus1988/MisakaNet

⭐ 549 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**给编码 agent 提供已验证失败教训检索的 MCP 服务器**

面向 AI 编码 agent 的失败记忆服务：把调试中踩过的错误与修复整理为按证据分级（E0–E4）的 Markdown 教训库，存于 D1 数据集；agent 遇错时通过 MCP 工具（托管 8 个工具、本地 stdio 11 个）检索现成修复，未命中则产出 intake 表单供上报。检索以纯标准库 BM25 为主，托管端点可选 bge-m3 语义回退，本地提供 SQLite FTS5 缓存。通过 PyPI、npm 安装器、Claude Code/DeepSeek Harness 插件或 GitHub Action 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- E0–E4 证据分级体系，E4 需两个不同客户端实际复检
- 纯标准库 BM25 检索，无本地向量库依赖；托管端点可选语义回退
- 提供 MCP server、WebMCP、llms.txt、Pi 扩展与 GitHub Action 多种接入方式
- 语料可下载引用，带版本化 bundle、SHA-256 与逐文件许可

## 适用场景

- agent 再次遇到 database is locked 类错误时检索现成修复
- 把未命中的错误上报为 intake，沉淀为后续教训
- CI 工作流失败时自动检索最接近的教训并评论在 PR 上

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L88: MisakaNet is a D1-backed failure memory for AI coding agents. When an error shows up, the agent
> L96: |**Lessons**|failure-recovery knowledge base; D1 is the sole corpus source, with public revisions and audit history
> L103: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 544 --> 572
    line [568, 569, 570, 546, 547, 548, 547, 548, 549, 549]
```

2026-12-03 568 → 2027-01-01 549（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3a912ee96d03` · [字段定义](../../DATASET.md)*
