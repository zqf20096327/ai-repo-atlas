# Ikalus1988/MisakaNet

⭐ 549 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护

**给编程 agent 的故障记忆 MCP 服务器：检索已验证的错误修复教训**

以 git 仓库承载的故障记忆库，通过 MCP 服务器（本地 stdio 11 个工具、托管端点 8 个工具）与 WebMCP、llms.txt 暴露检索能力。每条教训是仓库中的 Markdown 文件，按 E0–E4 证据分级并如代码般评审；检索默认用 Python 标准库实现的 BM25，托管端点在无命中时提供可关闭的语义回退。未命中的错误可通过 intake 上报，经流水线成为新教训；语料可下载、含逐文件 SHA-256 与许可声明，另有 267 查询的检索基准与 GitHub Action 形式的 CI 命中评论。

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

- 1.3k+ 条按 E0–E4 证据分级、如代码评审的故障教训
- BM25 基于标准库实现，本地无向量库依赖，热查询中位延迟约 2 ms（测试预算）
- 支持多种接入方式：MCP 端点、Claude Code 插件、DeepSeek Harness 插件、pip 库、GitHub Action
- 语料版本化发布，附基准查询集与逐文件校验和

## 适用场景

- 编程 agent 遇到报错时先检索已验证的修复方案而不是自行猜测
- CI 工作流失败时自动在 PR 上评论最接近的历史教训
- 把团队踩过的坑沉淀为可检索、可审计的知识库
- 用检索基准评估故障知识库的召回质量

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L88: MisakaNet is a git-backed failure memory for AI coding agents. When an error shows up, the agent
> L96: |**Lessons**|failure-recovery knowledge base, open and auditable under `lessons/`|
> L103: |❌ an agent runtime|✅ a searchable lesson database|

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546, 547, 548, 547, 548, 549, 549]
```

2026-12-01 567 → 2026-12-30 549（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `750728825788` · [字段定义](../../DATASET.md)*
