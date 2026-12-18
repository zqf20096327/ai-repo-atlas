# mindspore-ai/hyper-parallel

⭐ 231 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 的大模型分布式训练加速框架**

为昇腾 SuperPoD 集群提供分布式并行加速的训练框架，覆盖集群级并行与片上多核并行。核心机制包括：通过声明式接口将并行、重计算、offload 与模型代码解耦；直接读取 Hugging Face 配置与权重并复用 Transformers 模型实现；支持计算、通信、数据预处理与随机数生成全链路确定性（可复现实验、检测 SDC）；在 eager 执行之上支持受限局部动态转静态。以 Python 包发布，使用 torchrun 启动训练，按语义化版本每月 beta、每季稳定版发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式注入并行/重计算/offload，模型代码与系统优化解耦
- 兼容 Hugging Face 生态，直接读取配置与预训练权重
- 端到端确定性训练，支持位级对齐校验与 SDC 检测
- 支持 FP8 混合精度与 CPU DRAM/NPU HBM 池化管理

## 适用场景

- 在昇腾 SuperPoD 集群上训练 Qwen3/DeepSeek 等大模型
- 需要复现训练结果或排查静默数据错误的分布式训练
- 复用现有 Transformers 模型实现并加入分布式逻辑

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo
> L71: torchrun --standalone --nproc_per_node=8 \

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 214 --> 232
    line [215, 216, 217, 216, 219, 221, 222, 224, 229, 231, 231]
```

2026-11-19 215 → 2026-12-18 231（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b8c92526efc4` · [字段定义](../../DATASET.md)*
