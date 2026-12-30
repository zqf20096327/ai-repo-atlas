# mindspore-ai/hyper-parallel

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 的分布式并行训练加速框架**

HyperParallel 为华为昇腾 SuperPoD 集群提供分布式并行训练加速，覆盖集群级 SPMD/MPMD 并行与片上多核并行。通过声明式接口将并行、重计算、offload 与模型代码解耦；直接读取 Hugging Face 配置与权重并复用 Transformers 实现；支持计算、通信、数据预处理与随机数生成的端到端确定性（bitwise 校验）；支持 CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度与 FP8 混合精度训练。面向在昇腾 NPU 上训练大语言与多模态模型的开发者与科研人员。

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

- 声明式注入并行/重计算/offload，与模型代码解耦
- 兼容 Hugging Face 生态，直接读取模型配置与预训练权重
- 端到端确定性训练与 bitwise 对齐校验（可检测 SDC）
- CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度与 FP8 混合精度

## 适用场景

- 在昇腾 SuperPoD 上训练 Qwen/DeepSeek 等大模型
- 需要可复现（确定性）训练结果以排查 SDC 的场景
- 对已有 Transformers 模型注入并行逻辑做大规模训练

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo
> L29: - **Hugging Face ecosystem compatibility**: HyperParallel reads Hugging Face model configurations and pretrained we

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 215 --> 234
    line [216, 219, 221, 222, 224, 229, 231, 230, 231, 232, 233, 233]
```

2026-12-01 216 → 2026-12-30 233（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d266091bca82` · [字段定义](../../DATASET.md)*
