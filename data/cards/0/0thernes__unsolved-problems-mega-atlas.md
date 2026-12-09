# 0thernes/unsolved-problems-mega-atlas

⭐ 3 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/0thernes/unsolved-problems-mega-atlas) · [官网](https://0thernes.github.io/unsolved-problems-mega-atlas/) · 个人维护

**2,006 条未解难题的知识图谱数据集与离线检索工具套件**

开源数据集与软件套件：将 2,006 条去重后的未解/开放/困难问题按 8 大支柱 × 28 超域 × 8 基底 × 7 抽象层组织，构建 6,136 边知识图谱；附带 103 条关于软件模型的 Lean 4 定理、12 页 LaTeX 白皮书、每日自动同步 17 个开放问题清单与 Left to Solve 26 条战线（62,790 目标）的镜像、离线 SQLite FTS5 混合检索（自称 MRR@5 100%）及 13 工具 MCP stdio 服务器。README 明示零问题被解决、Lean 定理仅涉及软件模型、自评分数为 AI 辅助编辑估计。面向数学/科研人员与需要接入检索工具的 agent 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,006 条去重开放问题构成 6,136 边双连通知识图谱（NetworkX 审计）
- 103 条经审计的 Lean 4.35.0 软件模型定理，5 种实现 6 项内核检查
- 离线 SQLite FTS5 混合检索与 13 工具 MCP 服务器（零外部 SDK）
- 每日 06:00 UTC 自动同步 17 个开放问题清单与 62,790 目标镜像

## 适用场景

- 按分类体系浏览和检索跨领域未解科学难题
- 在本地离线查询开放问题的状态与交叉引用
- 通过 MCP 将问题图谱接入 Claude Code/Cursor 等 agent 客户端
- 复现 Lean 定理审计与确定性数据重建

## 场景标签

`知识图谱` `RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L18: An open dataset and software suite that catalogues **`2,006` deduplicated unsolved, open and hard problems** across
> L24: - **Offline SQLite FTS5 hybrid search** (`100.0%` MRR@5, `25/25` top-1 on the benchmark queries, enforcing filters 
> L85: Connect Claude Code, Antigravity, Cursor, or Gemini CLI directly (zero external MCP SDK required):

## 星数曲线

```mermaid
xychart-beta
    title "0thernes/unsolved-problems-mega-atlas 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `38b30969d622` · [字段定义](../../DATASET.md)*
