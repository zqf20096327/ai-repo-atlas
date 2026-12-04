# MiniMax-AI/MiniMax-M4

⭐ 144 · 推送 2026-12-03 · [GitHub](https://github.com/MiniMax-AI/MiniMax-M4) · 组织维护 · 中文 README

**MiniMax 开放权重多模态 MoE 大模型（权重即将发布）**

MiniMax-M4 是开放权重的原生多模态混合专家（MoE）模型，总参数 2.74T，每 token 激活 66B，上下文窗口 1M token。README 介绍其技术机制：模型—系统协同设计、MiniMax Sparse Attention 2 与 MFlashKV 将运行时 KV 缓存卸载至 SSD、多教师在线策略蒸馏（MOPD）整合并行训练的领域专家模型。当前权重尚未发布，页面提供技术报告 PDF 与社区链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 开放权重 MoE 模型：2.74T 总参数、66B 激活、1M token 上下文
- MSA2 稀疏注意力与 MFlashKV 支持将 KV 缓存卸载到 SSD
- 通过 MOPD 多教师蒸馏整合多个领域专家模型

## 适用场景

- 长上下文编码与 agentic 任务推理
- 在 Ascend 950DT 等加速器上进行高吞吐推理

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L16: We will release the weights soon.
> L22: We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with
> L33: on-policy distillation (MOPD). Evaluations show that M4 advances the intelligence frontier of open-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `85399ebbd2ba` · [字段定义](../../DATASET.md)*
