# mindspore-ai/hyper-parallel

⭐ 231 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向 Ascend SuperPoD 集群的分布式训练加速框架**

HyperParallel 为 Ascend SuperPoD 提供分布式并行训练加速，覆盖集群级并行与片上多核并行；设计上通过声明式接口将并行、重计算、offload 等逻辑与模型代码解耦注入，可直接读取 Hugging Face 模型配置与预训练权重并复用 Transformers 实现，支持 CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、FP8 混合精度训练，以及跨计算/通信/数据预处理的端到端确定性训练。面向训练大语言与多模态模型的开发者，以 torchrun 方式启动训练，文档含 API 参考与训练配置指南。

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
- 直接读取 Hugging Face 配置与权重，复用 Transformers 模型实现
- 端到端确定性训练，支持比特对齐校验与 SDC 检测
- CPU DRAM 与 NPU HBM 池化管理及拓扑感知调度

## 适用场景

- 在 Ascend SuperPoD 集群上训练 Qwen3/DeepSeek 等大模型
- 需要可复现训练结果或排查静默数据错误的场景
- 基于 Hugging Face 模型低成本迁移到分布式并行训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 213 --> 232
    line [214, 215, 216, 217, 216, 219, 221, 222, 224, 229, 231]
```

2026-11-17 214 → 2026-12-16 231（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `97cc8c5dcb69` · [字段定义](../../DATASET.md)*
