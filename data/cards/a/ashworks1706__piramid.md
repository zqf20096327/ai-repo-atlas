# ashworks1706/piramid

⭐ 16 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ashworks1706/piramid) · [官网](https://piramiddb.com) · 个人维护

**Rust 编写的 LLM 推理运行时与向量数据库组合库**

Piramid 将 LLM 推理运行时与向量数据库合并：运行时执行支持的模型检查点，管理生成与 KV cache，并通过 HTTP 提供服务；数据库以持久化集合存储文档、嵌入与元数据，支持精确/IVF 向量搜索、范围搜索与元数据过滤，且在未加载生成模型时集合仍可搜索。支持 Qwen2/Qwen3 检查点（经 Candle）、CPU 或 CUDA 运行，附带 Python 客户端与 HTTP API。检索增强生成目前处于实验阶段，forward-pass hook 为 no-op，检索在 prefill 前完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 实现，运行时与向量数据库二合一
- 精确与 IVF 向量搜索，CPU 或 CUDA 执行
- 支持 Qwen2/Qwen3 检查点，KV cache 管理与批处理调度
- 集合持久化，无生成模型加载时仍可搜索

## 适用场景

- 部署本地 LLM 推理并同时管理嵌入向量集合
- 对生成过程进行检索增强的实验
- 构建基于 HTTP API 的自托管推理与检索服务

## 场景标签

`向量数据库` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L5: Piramid is written in Rust and combines an LLM inference runtime with a vector database.
> L16:  and generation with supported Qwen2 and Qwen3 checkpoints through Candle.

## 星数曲线

```mermaid
xychart-beta
    title "ashworks1706/piramid 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f0afecf9e7ad` · [字段定义](../../DATASET.md)*
