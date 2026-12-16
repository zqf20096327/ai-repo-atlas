# fsdatalab/quail

⭐ 287 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**SQL 中的 AI 函数推理引擎：用 SQL 调模型处理文本**

Quail 是 Apache DataFusion 的扩展，让用户在 SQL 中调用 AI 函数：AI.IF、AI.CLASSIFY、AI.EXTRACT、AI.MAP 等函数把行内文本发给模型并返回模型答案，其余 SQL 由 DataFusion 解析、规划与执行。需 Python 3.12 与受支持的 CUDA GPU，通过 pip 安装，也提供 Rust crate 与 Quail Server（在远程 GPU 机器上运行查询，客户端断开后查询继续）。支持 Qwen3 系列、Gemma、决策模型等，文档列明各模型所需 GPU。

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

- 在 SQL 中提供 AI.IF/AI.SCORE/AI.CLASSIFY/AI.EXTRACT 等 AI 函数
- 基于 Apache DataFusion 解析、规划与执行 SQL
- 提供 Rust crate（quail::Session）与 Quail Server 远程 GPU 运行方式
- 单次读取同时服务多个 AI 函数，仅对 AI.IF 保留的行做分类

## 适用场景

- 用 SQL 过滤并标注大批量评论文本
- 对非结构化文档做抽取与分类查询
- 在远程 GPU 服务器上提交并运行 SQL AI 查询

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: Quail runs SQL with AI functions. An AI function, such as
> L15: Quail is an Apache DataFusion extension:

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 179 --> 294
    line [188, 190, 192, 193, 196, 197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 248, 279, 282, 283, 285]
```

2026-11-17 188 → 2026-12-16 285（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `8448fcc29bcc` · [字段定义](../../DATASET.md)*
