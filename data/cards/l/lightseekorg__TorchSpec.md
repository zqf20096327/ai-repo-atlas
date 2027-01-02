# lightseekorg/TorchSpec

⭐ 291 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lightseekorg/TorchSpec) · [官网](https://pytorch.org/blog/torchspec-speculative-decoding-training-at-scale/) · 组织维护

**训练推测解码草稿模型的 PyTorch 原生训练框架**

面向生产工作负载的 torch 原生推测解码草稿模型训练框架：将推理与训练完全解耦，推理引擎组通过 Mooncake store 直接向分布式训练 worker 流式传输隐状态，两侧可独立扩展。支持 EAGLE3、DFlash、DSpark 等草稿训练模式，提供离线回放训练、断点恢复/续训、FSDP 到 HF 格式转换与词表剪枝、验收长度基准测试等工具。提供多个已发布的草稿模型权重，采用 conda 脚本安装并支持多种推理后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理/训练解耦架构，经 Mooncake store 流式传输隐状态
- 多推理后端：vLLM、TokenSpeed、TensorRT-LLM、SGLang、HF Transformers
- 离线回放训练：开发场景可只用 1 张 GPU
- FSDP→HF 转换、词表剪枝（d2t/t2d 映射）与验收基准工具

## 适用场景

- 为大模型推理平台训练 EAGLE3/DSpark 草稿模型以加速推测解码
- 用离线回放模式在单 GPU 上迭代草稿训练实验
- 将 FSDP 训练检查点转换为 HuggingFace 格式发布
- 对比不同草稿检查点的验收长度指标

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: TorchSpec is a torch-native speculative decoding training framework. Our mission is to make draft model training fa
> L17: We introduce a disaggregated way of training speculative decoding draft models where inference and training are ful
> L78: |vLLM|First-class|Available|

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/TorchSpec 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 272 --> 292
    line [273, 275, 276, 277, 278, 289, 290, 291, 291]
```

2026-12-04 273 → 2027-01-02 291（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `834196215554` · [字段定义](../../DATASET.md)*
