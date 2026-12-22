# AOSSIE-Org/OpenVerifiableLLM

⭐ 35 · Python · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/AOSSIE-Org/OpenVerifiableLLM) · [官网](https://huggingface.co/datasets/AOSSIE/openverifiable-enwiki-20260901-20260918-r1-evidence) · 组织维护

**可逐位验证训练过程的开源小模型及其验证工具链**

提供 23.1M 参数模型的完整训练记录：训练确定性（固定种子、确定性 CUDA 内核、禁用 TF32），每 38 个边界保存 checkpoint，训练过程切为 37 段并以 SHA-256 哈希链写入 chain.jsonl，链头经 DigiCert 与 FreeTSA 时间戳（RFC 3161）。用户可在同型号 GPU 上重算任一段并逐位比对以验证训练，或先做无需 GPU 的文件一致性检查。含 ollama 演示命令、RunPod 验证模板与 GSoC 2026 报告；仅承诺训练 GPU 型号上比特一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个训练段逐位重算验证，哈希链 chain.jsonl + 双时间戳权威锚定
- 训练数据可从原始 Wikipedia dump 逐字节重建
- 无需 GPU 的一致性检查（10 分钟）与约 1 小时的单段重算验证两级路径
- 支持 fork：可证明某模型从未在特定文章上训练

## 适用场景

- 自行重算训练段核验模型发布权重与训练记录一致
- 研究可复现/确定性训练的实现方式
- 在 RunPod 上租用 RTX 5090 做独立段验证并回报社区

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: When a model is published, you usually have to trust how it was made. OpenVerifiableLLM makes the
> L52: |**verification**|Recomputing a segment from its checkpoint and comparing the result bit for bit|
> L92: Training is deterministic (fixed seed, deterministic CUDA kernels, no TF32). Every step checks that

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/OpenVerifiableLLM 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 25 --> 36
    line [26, 27, 28, 29, 30, 31, 34, 35, 35]
```

2026-11-23 26 → 2026-12-22 35（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3f995cbf53f6` · [字段定义](../../DATASET.md)*
