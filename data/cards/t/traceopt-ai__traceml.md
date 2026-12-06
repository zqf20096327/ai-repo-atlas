# traceopt-ai/traceml

⭐ 190 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/traceopt-ai/traceml) · [官网](https://traceopt.ai/) · 组织维护

**诊断 PyTorch 训练缓慢原因、对比运行并拦截性能回退的观测工具**

TraceML 拆解训练步耗时，识别瓶颈类型（输入受限、H2D 传输、计算、rank 掉队、内存增长等），训练结束输出终端诊断报告并写入 JSON/文本文件。对 Hugging Face Trainer、PyTorch Lightning、RF-DETR 等标准 trainer API 无需改脚本，用 `traceml run` 替换 python/torchrun 即可；自定义循环提供 `traceml.init()` 与 `trace_step()`。支持多节点分布式 rank 对齐与掉队检测、JSONL 实时遥测导出、两份运行摘要的对比以及 CI 性能回退门禁。诊断可回写到 W&B/MLflow 运行。Python 3.10+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拆解训练步耗时并输出瓶颈类型诊断与证据
- 多节点/多 GPU rank 对齐与掉队（straggler）定位
- traceml compare 对比两次运行并支持 CI 回退门禁（回退百分比阈值与退出码）
- 诊断结果回写 W&B/MLflow，支持 JSONL 实时遥测与 HTML 报告导出

## 适用场景

- 排查 DataLoader、传输或 GPU 计算哪一段拖慢了训练
- 定位分布式训练中拖慢整体进度的 rank 或节点
- 改了 batch size 或基础设施后对比前后两次运行的耗时
- 在 CI 中设置步耗时回退阈值，自动拦截性能劣化

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: **Diagnose slow PyTorch training. Compare runs and catch performance regressions.**
> L30: TraceML breaks down training-step time, identifies likely bottlenecks,
> L131: TraceML writes its diagnosis into the W&B or MLflow run you already use, so

## 星数曲线

```mermaid
xychart-beta
    title "traceopt-ai/traceml 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-12", "2026-11-13", "2026-11-27", "2026-12-06"]
    y-axis "stars" 187 --> 191
    line [189, 188, 189, 190, 190]
```

2026-11-02 189 → 2026-12-06 190（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ffb432c986fc` · [字段定义](../../DATASET.md)*
