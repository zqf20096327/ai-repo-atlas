# fsdatalab/quail

⭐ 305 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**在 SQL 中运行 AI 函数的推理引擎**

Quail 是面向 SQL 内 AI 函数的开源推理引擎，提供 Python 与 Rust API，支持对文本列做过滤、连接、分类与信息抽取，可处理客户评论、文档、agent trace 等文本。引擎基于 Apache DataFusion 构建，联合优化查询执行与模型推理：自定义 KV cache 管理、调度与批处理算法、shared-prefix attention 的 GPU kernel，并采用自适应推测解码草稿长度与 KV 内存分配等策略。安装方式为 uv/pip 安装 Python 包，另发布 crates.io 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 SQL 中对任意文本列执行分类、过滤、连接、抽取等 AI 函数
- 提供 Python 与 Rust 双 API
- 基于 Apache DataFusion，联合优化查询执行与模型推理
- 自定义 KV cache 管理、调度批处理与 GPU kernel

## 适用场景

- 对客户评论或文档批量做分类与信息抽取
- 分析 agent trace，如统计测试失败后 agent 首先编辑的文件类型
- 在 SQL 查询流程中利用 KV cache 复用与条件跳过降低推理开销

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Quail is a high-performance inference engine for AI functions in SQL.
> L46: Quail builds on Apache DataFusion and

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 187 --> 315
    line [197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 248, 279, 282, 283, 285, 287, 290, 291, 296, 298, 300, 302, 303, 304, 305]
```

2026-11-27 197 → 2026-12-26 305（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c70a62ceb0c5` · [字段定义](../../DATASET.md)*
