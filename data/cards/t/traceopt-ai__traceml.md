# traceopt-ai/traceml

⭐ 191 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/traceopt-ai/traceml) · [官网](https://traceopt.ai/) · 组织维护

**诊断 PyTorch 训练瓶颈、对比运行并拦截性能回退的工具**

TraceML 对训练步骤耗时做分解，识别输入受限、传输受限、算力受限、rank 掉队、内存增长等瓶颈，并给出下一步排查建议。对 Hugging Face Trainer、PyTorch Lightning、RF-DETR 等标准训练 API 自动生效，自定义循环提供显式插桩 API；支持 torchrun 替换方式的多节点分布式诊断与 straggler 检测。结果可导出为 JSONL/HTML 报告，写入已有的 W&B 或 MLflow run，比较两次运行并作为 CI 性能回退门禁返回退出码。经 pip 安装，用 `traceml run` 运行现有训练脚本。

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

- 自动接入 Hugging Face Trainer / PyTorch Lightning / RF-DETR，无需改脚本
- 分布式 rank 耗时对齐与 straggler 定位（DDP/FSDP，多节点需共享日志目录）
- 运行对比与 CI 性能回退门禁，输出 JSON 与文本报告
- 实时遥测导出至 JSONL、自定义后端或 W&B/MLflow

## 适用场景

- 定位训练慢是 DataLoader 输入瓶颈还是 GPU 计算瓶颈
- 多节点分布式训练找出拖慢整体的 rank
- 修改 DataLoader/批大小/基础设施后对比两次运行效果
- 在 CI 中设置步时回退阈值拦截性能退化

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: **Diagnose slow PyTorch training. Compare runs and catch performance regressions.**
> L30: TraceML breaks down training-step time, identifies likely bottlenecks,
> L35: - **Distributed diagnosis:** compare rank timings and identify stragglers

## 星数曲线

```mermaid
xychart-beta
    title "traceopt-ai/traceml 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-29"]
    y-axis "stars" 189 --> 192
    line [190, 191, 191]
```

2026-11-30 190 → 2026-12-29 191（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d426502aca26` · [字段定义](../../DATASET.md)*
