# mindspore-ai/hyper-parallel

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/mindspore-ai/hyper-parallel) · 组织维护 · 中文 README

**面向昇腾 SuperPoD 的大模型分布式训练加速框架**

HyperParallel 为 Ascend SuperPoD 集群提供分布式并行训练加速，覆盖集群级 SPMD/MPMD 与片上多核 MPMD，支持 CPU DRAM 与 NPU HBM 池化管理、拓扑感知调度、通信路径规划与 FP8 混合精度训练。通过声明式接口将并行、重计算、offload 与模型代码解耦；直接读取 Hugging Face 模型配置与权重，复用 Transformers 实现。支持端到端确定性训练（含位对齐校验）与局部动静态图转换，按语义化版本每月 beta、每季 stable 发布，Apache 2.0 许可。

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
- 端到端确定性训练，支持位对齐校验与 SDC 检测
- CPU DRAM 与 NPU HBM 池化管理及拓扑感知调度

## 适用场景

- 在昇腾 SuperPoD 上训练 Qwen3、DeepSeek-V3 等大模型
- 对已有 Hugging Face 模型注入 TP/CP/EP/PP 并行逻辑
- 需要可复现训练结果或检测静默数据损坏的场景

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L23: HyperParallel provides distributed parallel acceleration for Ascend SuperPoDs. Designed for resource pooling, peer-
> L27: - **Decoupling model code from system optimization**: HyperParallel separates parallelism, recomputation, and offlo

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/hyper-parallel 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-05"]
    y-axis "stars" 93 --> 232
    line [116, 104, 117, 191, 204, 212, 214, 215, 216, 217, 216, 219, 221]
```

2026-11-02 116 → 2026-12-05 221（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `71bba114b4ad` · [字段定义](../../DATASET.md)*
