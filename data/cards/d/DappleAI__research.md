# DappleAI/research

⭐ 4 · MIT · 推送 2026-11-29 · [GitHub](https://github.com/DappleAI/research) · 组织维护

**面向日常用户的 AI 编排层研究论文与配套代码索引**

DappleAI 的研究索引仓库：收录 5 篇 PDF 论文（Litepaper、可用性分析、市场分析、技术论文、SQL 上下文工程），论证开放式提示框把任务框架、上下文与模型选择负担转移给普通用户，并提出由 DPCI、Task Ontology、角色系统与模型路由组成的自适应编排层。配套开源代码为 Rust 引擎 dapple-core 与 SQL 预处理器 sql-composer。核心方法标注 patent pending，论文采用 CC-BY-4.0，其余为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 篇可下载 PDF 论文，覆盖可用性、市场、架构与数据库层上下文工程
- 提出 DPCI 与 DDE 两个结构化上下文方法（标注 patent pending）
- 配套 Rust 代码：dapple-core 引擎与 sql-composer SQL 预处理器
- 支持 Claude、本地 Mistral 或自托管模型运行同一工作流

## 适用场景

- 研究 AI 可用性与采纳瓶颈的结构性成因
- 了解任务框架、上下文注入与模型路由的架构设计
- 为数据库团队组织可供 AI agent 读取的 SQL 模板

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L7: This repository indexes the research behind that design; user and market analysis, the architecture we propose, our 
> L19: ## Papers

## 星数曲线

```mermaid
xychart-beta
    title "DappleAI/research 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `540d8d4b48b6` · [字段定义](../../DATASET.md)*
