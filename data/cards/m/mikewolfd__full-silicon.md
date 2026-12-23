# mikewolfd/full-silicon

⭐ 7 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mikewolfd/full-silicon) · [官网](https://mikewolfd.github.io/full-silicon/) · 个人维护

**让 Apple Silicon 全芯片并行运转的离线批量推理引擎套件**

针对 MLX 只调度 Metal GPU、Core ML 只调度神经引擎的现状，本仓库提供多包 monorepo（fast-bge-small、fast-qwen4、fast-ocr 等 9 个工作负载包），按序列长度把批量任务拆分给 Metal GPU 与 16 核 ANE 并发执行，结合零填充序列打包、共享 KV 缓存、INT8/二值向量索引，在统一内存内运行嵌入、OCR、schema 约束 JSON 抽取、决策评分与 35B MoE 推理。仅支持 Apple Silicon Mac，README 声明推理不依赖 torch/transformers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双加速器调度：长序列走 Metal GPU、短序列走 16 核 ANE，输出按输入顺序合并
- 9 个 fast-* 工作负载包覆盖嵌入、OCR、JSON 抽取、决策评分与 35B-A3B MoE
- fast-worker 提供零第三方依赖的多机 GPU/CPU/ANE/内存任务队列，可跨 Linux 运行
- fast-qwen4 提供兼容 OpenAI 的 SSE 服务端点

## 适用场景

- 在本地 Mac 上离线批量生成文档嵌入并做 10 万级混合检索
- 批量抽取 PDF 的 Markdown 与表格
- 对 RAG 回答做 groundedness 检查与标签决策
- 批量运行 schema 约束的 JSON 信息抽取流水线

## 场景标签

`推理引擎` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: Stock MLX runs the Metal GPU and leaves the 16-core Apple Neural Engine asleep. Core ML runs the Neural Engine and l
> L7: **Full Silicon** turns the whole chip on—Metal GPU, 16-core ANE, CPU SIMD/AMX, and unified memory working concurrent

## 星数曲线

```mermaid
xychart-beta
    title "mikewolfd/full-silicon 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-23"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-12 6 → 2026-12-23 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4bf1ce10413a` · [字段定义](../../DATASET.md)*
