# mindspore-ai/hyper-parallel

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 的分布式训练加速框架**

由 MindSpore Parallel Training System SIG 维护的分布式并行加速框架，面向 Ascend SuperPoD 集群上的大语言与多模态模型训练。核心机制：以声明式接口将并行、重计算、offload 与模型代码解耦；直接读取 Hugging Face 配置与权重并复用 Transformers 实现；提供 CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、FP8 混合精度训练，以及端到端确定性训练与位对齐校验。支持 SPMD/MPMD 等并行范式，提供 torchrun 启动的训练示例与 fully_shard 等核心 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式注入并行/重计算/offload，模型代码与系统优化解耦
- 直接读取 Hugging Face 模型配置与权重，复用 Transformers 实现
- 端到端确定性训练与位对齐校验，可检测 SDC
- CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、FP8 混合精度

## 适用场景

- 在 Ascend SuperPoD 上训练 Qwen/DeepSeek 等大模型
- 复用 Hugging Face 模型实现并注入分布式并行逻辑
- 需要可复现训练结果、排查静默数据损坏的场景
- 通过 fully_shard 等核心 API 自定义数据并行切分

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo
> L129:  <a id="parallel-training-system-sig" href="https://www.mindspore.cn/sig/Parallel%20Training%20System">

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 215 --> 234
    line [216, 219, 221, 222, 224, 229, 231, 230, 231, 232, 233, 233]
```

2026-12-02 216 → 2026-12-31 233（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `52fc103a556e` · [字段定义](../../DATASET.md)*
