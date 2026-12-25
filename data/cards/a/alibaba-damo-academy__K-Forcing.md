# alibaba-damo-academy/K-Forcing

⭐ 19 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/alibaba-damo-academy/K-Forcing) · [官网](https://arxiv.org/abs/2606.10820) · 组织维护

**研究者：单次前向联合生成 K 个 token 的语言模型推理实现**

论文 K-Forcing 的官方实现：将自回归语言模型蒸馏为 push-forward 语言模型（PFLM），一次前向传播联合生成 k 个 token，输出长度固定且复用原 AR 骨干，适合批处理推理加速。仓库提供推理代码与预训练检查点（OWT/LM1B 数据集，k=4），脚本统一支持 AR、PFLM、MDLM 三种推理方式，检查点未指定时自动从 HuggingFace 下载。安装依赖 uv 与 flash-attn wheel（CUDA 12 + torch 2.8 + Python 3.11 的 x86_64 wheel）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次前向传播联合生成 k 个 token（PFLM，k 最多 4）
- 推理脚本同时支持 AR、PFLM、MDLM 三种解码方式
- 检查点自动从 HuggingFace 下载，含 KV-cache 与频率惩罚选项

## 适用场景

- 研究批式推理加速中一次生成多个 token 的解码范式
- 对比 AR、speculative decoding、MDLM 与 PFLM 的推理行为
- 在自己的文本前缀上用预训练 PFLM 检查点做批式生成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: This repository provides inference code and pretrained checkpoints for K-Forcing.
> L12: K-Forcing distills an autoregressive (AR) language model into a **push-forward language model (PFLM)** that generat
> L48: `batch_inference_with_prefix.py` supports AR, PFLM, and MDLM inference with batched generation from text prefixes a

## 星数曲线

```mermaid
xychart-beta
    title "alibaba-damo-academy/K-Forcing 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `df5ed601b04d` · [字段定义](../../DATASET.md)*
