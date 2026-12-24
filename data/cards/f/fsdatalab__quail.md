# fsdatalab/quail

⭐ 303 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**在 SQL 中逐行调用语言模型的开源推理引擎**

基于 Apache DataFusion 扩展的查询引擎，提供 AI 函数以在 SQL 中逐行调用语言模型，可从 Python 或 Rust 运行查询。关键机制：AI 函数的查询规划最大化 KV cache 命中，并跨行批量调用以降低宿主开销，适合多个 AI 函数读取同一文档的场景。运行本地模型需 Python 3.12 与受支持的 GPU；另提供 Quail Server 支持在远程 GPU 机器上执行查询，客户端经 SSH 端口转发以 gRPC 端点连接。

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

- SQL 中逐行调用语言模型的 AI 函数（AI.IF/AI.EXTRACT/AI.SCORE）
- 查询规划最大化 KV cache 命中并跨行批量调用
- 提供 Python 包与 Rust 模块，支持从两种语言查询
- Quail Server 支持远程 GPU 执行，客户端断开后查询继续运行

## 适用场景

- 在支持工单与修复记录间用模型判断是否描述同一 bug
- 用 SQL 对 10 万条影评做过滤与打分
- 本地无 GPU 时把查询提交到远程 GPU 服务器执行

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: Quail extends Apache DataFusion with
> L11: _AI functions_ for calling language models row by row in SQL. You can
> L14: DataFusion plans and runs the relational operators. Quail

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 182 --> 314
    line [193, 196, 197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 248, 279, 282, 283, 285, 287, 290, 291, 296, 298, 300, 302, 303]
```

2026-11-25 193 → 2026-12-24 303（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c15df0267299` · [字段定义](../../DATASET.md)*
