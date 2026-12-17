# fsdatalab/quail

⭐ 287 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/fsdatalab/quail) · [官网](https://fsdatalab.github.io/quail) · 组织维护

**SQL 中按行调用语言模型的推理引擎，面向 Python/Rust 开发者**

基于 Apache DataFusion 扩展的推理引擎：在 SQL 中提供按行调用语言模型的 AI 函数（如 AI.IF、AI.EXTRACT、AI.SCORE），由 DataFusion 执行关系算子，Quail 负责规划 AI 函数调用，最大化 KV cache 命中并在行间批处理以降低开销。支持 Python 与 Rust 运行查询，可本地 GPU 运行模型，也可通过 Quail Server 在远程 GPU 上执行并经 gRPC/SSH 端口转发提交查询，客户端断开后服务器继续执行。构建需 Python 3.12，源码构建涉及 Rust 工具链。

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

- SQL 中按行调用 LLM 的 AI 函数（AI.IF/AI.EXTRACT/AI.SCORE 等）
- KV cache 复用与跨行批处理优化多个 AI 函数读同一文档的场景
- Python 与 Rust 双语言接口，支持本地与远程 GPU（Quail Server + gRPC）

## 适用场景

- 对支持工单等表格数据按行调用模型做判断、抽取与打分
- 对十万级评论文本做批量筛选与分类
- 在远程 GPU 机器上运行模型，本地客户端提交 SQL 查询

## 场景标签

`推理引擎` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Quail extends Apache DataFusion with
> L8: plans the AI functions
> L107: ## Running queries on a remote GPU

## 星数曲线

```mermaid
xychart-beta
    title "fsdatalab/quail 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 181 --> 296
    line [190, 192, 193, 196, 197, 200, 201, 203, 211, 210, 211, 216, 218, 235, 247, 248, 279, 282, 283, 285, 287]
```

2026-11-18 190 → 2026-12-17 287（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2cf4bd544ab7` · [字段定义](../../DATASET.md)*
