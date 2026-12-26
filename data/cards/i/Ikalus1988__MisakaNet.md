# Ikalus1988/MisakaNet

⭐ 548 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**为编码 agent 提供可检索的失败经验知识库**

基于 git 仓库的失败记忆 MCP 服务：每条 lesson 是仓库中的 Markdown 文件，按 E0–E4 证据等级分级并像代码一样评审；检索默认用 Python 标准库 BM25，托管端点在无命中时可选启用 bge-m3 语义回退。提供 8 工具托管端点与 11 工具本地 stdio 服务器，附带 GitHub Action 在 CI 失败时检索最近 lesson 评论到 PR，并发布版本化语料与检索基准产物。面向使用编码 agent 的开发者。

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

- E0–E4 证据分级：E4 需两个以上独立客户端实际复用
- 本地路径无需向量数据库，BM25 优先，语义回退可关闭
- GitHub Action 在 workflow 失败时检索 lesson 并评论到 PR
- 语料带 per-file SHA-256 与逐文件许可，可下载可引用

## 适用场景

- agent 遇到报错时检索已验证的修复方案，避免重复试错
- CI 工作流失败时自动匹配最接近的 lesson
- 把未命中错误提交为 intake，沉淀为后续 lesson

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: MisakaNet is a git-backed failure memory for AI coding agents. When an error shows up, the agent
> L58: |**Lessons**|failure-recovery knowledge base, open and auditable under `lessons/`|
> L64: |❌ a general memory system|✅ a failure-recovery knowledge layer|
> L65: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546, 547, 548, 547, 548]
```

2026-11-28 567 → 2026-12-26 548（-19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5c47c9708374` · [字段定义](../../DATASET.md)*
