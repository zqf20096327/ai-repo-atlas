# Ikalus1988/MisakaNet

⭐ 547 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**为 AI 编码代理提供故障经验记忆的 MCP 服务器**

以 git 仓库形式维护的失败恢复知识库：每条经验是经证据分级（E0-E4）与评审的 Markdown 文件，代理遇到错误时通过 MCP 工具检索已验证的修复方案，未命中则生成 intake 表单转入下一轮沉淀。检索默认基于 BM25，托管端点可选语义回退（bge-m3+Vectorize），本地无需向量数据库。另有 GitHub Action 在 CI 失败时将最接近的匹配评论到 PR，语料以带 SHA-256 的版本化 bundle 开放下载。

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

- 1.2k+ 条经证据分级（E0-E4）的失败恢复经验，E4 需两个不同客户端实际检索复用
- MCP 服务器提供 8 个工具（本地 stdio 版 11 个），含检索与 intake 提交
- BM25 检索为主，托管端点可禁用的语义回退（MISAKANET_SEMANTIC=0）
- 发布 267 查询检索基准及语料的版本化下载包（data.misakanet.org）

## 适用场景

- 编码代理反复踩同类错误时，让它先检索已验证的修复方案
- CI 工作流失败时自动在 PR 上评论最接近的故障经验
- 团队以 intake→review→CI 验证流程沉淀排错知识
- 下载语料做检索基准或复现研究

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: **Git-backed failure memory for AI coding agents.** An error shows up → the agent searches → it
> L51: Every lesson is a Markdown file: reviewed like code, graded by evidence, retrieved with BM25 over the
> L64: |❌ a general memory system|✅ a failure-recovery knowledge layer|
> L68: |❌ a general-purpose benchmark platform|✅ a corpus graded by evidence; a 267-query retrieval run is published, and 

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546]
```

2026-11-28 567 → 2026-12-16 546（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `17f0fae71ddc` · [字段定义](../../DATASET.md)*
