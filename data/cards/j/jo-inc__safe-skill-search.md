# jo-inc/safe-skill-search

⭐ 10 · Rust · MIT · 推送 2026-02-04 · [GitHub](https://github.com/jo-inc/safe-skill-search) · [官网](https://pradeep.md/2026/02/03/ai-agent-skills-database.html) · 组织维护

**面向 agent 开发者的本地技能注册表语义搜索工具**

用 Rust 编写的本地命令行工具，跨 clawdhub、anthropic、openai、jo 等技能注册表搜索 agent skill。基于 Tantivy（BM25）全文索引，通过 git 克隆仓库实现本地即时访问；默认只返回质量分 ≥80 的技能，可用 --min-score 覆盖阈值。质量分依据对 4,784 个技能的分析，按文档完整度、代码示例、工作流结构、错误处理等维度打分。数据以 SQLite 与索引文件形式存储在本地目录，仓库克隆约 100MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Tantivy（BM25）的本地全文搜索
- 默认质量过滤（分数 <80 被过滤，--min-score 可调）
- Git 克隆注册表实现本地即时访问
- 信任标识 [✓]/[⚠] 与质量分 [Q:score] 展示

## 适用场景

- 为 coding agent 快速查找可用的技能
- 按质量分筛选掉低质量技能后再安装
- 离线本地搜索多个技能注册表

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Fast local search across agent skill registries with **quality filtering** - only returns skills with score >= 80 by
> L13: - **Fast local search**: Tantivy (BM25) full-text search engine
> L15: - **Multiple registries**: Searches clawdhub, anthropic, openai, and jo skills

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/safe-skill-search 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `07fc21eb4e1f` · [字段定义](../../DATASET.md)*
