# fsdatalab/quail

⭐ 305 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**让开发者在 SQL 中运行 AI 函数的推理引擎**

Quail 是一个开源 SQL AI 函数推理引擎，提供 Python 与 Rust API，支持对文本列执行过滤、连接、分类和信息抽取等 AI 函数，可处理客户评论、文档、agent 轨迹等文本。引擎基于 Apache DataFusion 构建，联合优化查询执行与模型推理，实现自定义 KV cache 管理、调度与批处理算法以及共享前缀注意力的 GPU kernel，并引入自适应推测解码长度与自适应 KV 内存分配等查询处理技术。通过 uv 以 quail-engine 包安装。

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

- 在 SQL 中提供 AI.CLASSIFY、AI.IF、PROMPT 等 AI 函数
- 基于 Apache DataFusion 联合优化查询执行与模型推理
- 自定义 KV cache 管理、调度批处理与共享前缀注意力 GPU kernel
- 提供 Python 与 Rust 双 API

## 适用场景

- 对数据库文本列批量执行分类与信息抽取
- 分析 agent 轨迹中测试失败后的编辑行为
- 跳过无谓推理并复用 KV cache 以减少重复计算

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Quail is a high-performance inference engine for AI functions in SQL.
> L46: Quail builds on Apache DataFusion and
> L59: Quail is a project of the Full Stack Data Lab

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 187 --> 315
    line [197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 248, 279, 282, 283, 285, 287, 290, 291, 296, 298, 300, 302, 303, 304, 305, 305]
```

2026-11-28 197 → 2026-12-27 305（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e04148f7abdf` · [字段定义](../../DATASET.md)*
