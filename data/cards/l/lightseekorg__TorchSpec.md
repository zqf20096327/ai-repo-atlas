# lightseekorg/TorchSpec

⭐ 289 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lightseekorg/TorchSpec) · [官网](https://pytorch.org/blog/torchspec-speculative-decoding-training-at-scale/) · 组织维护

**为 LLM 训练投机解码草稿模型的开源框架**

TorchSpec 是一个 torch-native 的投机解码训练框架，采用推理与训练解耦的架构：推理引擎生成目标模型隐状态，经 Mooncake 存储流式传输给分布式训练 worker，两侧可独立扩缩。支持 EAGLE3、DFlash、DSpark 等草稿模型训练，推理后端一级支持 vLLM 与 TensorRT-LLM，SGLang 与 HuggingFace Transformers 为社区支持。提供断点续训、HF checkpoint 转换、词表剪枝与 W&B 日志等功能，源码安装需 Rust 工具链构建内置 Rust tokenizer。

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

- 推理-训练解耦，经 Mooncake 流式传输隐状态，两侧独立扩缩
- vLLM/TensorRT-LLM 一级推理后端支持，SGLang 与 HF 为社区支持
- 支持 EAGLE3/DFlash/DSpark 草稿模型训练与离线回放训练模式
- FSDP checkpoint 转 HF 格式与词表剪枝（d2t/t2d 映射）工具

## 适用场景

- 为自有推理平台训练 EAGLE3 等投机解码草稿模型
- 利用推理引擎隐状态在独立训练集群上训练 draft model
- 将训练好的草稿模型转成 HF 格式并做词表剪枝部署

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: TorchSpec is a torch-native speculative decoding training framework. We introduce a disaggregated way of training sp
> L62: |vLLM|First-class|Available|

## 星数曲线

```mermaid
xychart-beta
    title "lightseekorg/TorchSpec 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 271 --> 290
    line [272, 273, 275, 276, 277, 278, 289]
```

2026-12-01 272 → 2026-12-30 289（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e33988dd9e51` · [字段定义](../../DATASET.md)*
