# AOSSIE-Org/OpenVerifiableLLM

⭐ 45 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/AOSSIE-Org/OpenVerifiableLLM) · [官网](https://huggingface.co/datasets/AOSSIE/openverifiable-enwiki-20260901-20260918-r1-evidence) · 组织维护

**可逐步逐位复算训练过程的开源小模型项目**

AOSSIE 旗下的可验证语言模型项目：首个发布版为 23.1M 参数模型，对全量英文 Wikipedia 做一次确定性训练（固定种子、确定性 CUDA kernel、无 TF32），训练过程按 38 个边界切为 37 个 segment，每个 segment 可在他机逐位重算比对；训练记录以 SHA-256 哈希链（chain.jsonl）保存，链头经 DigiCert 与 FreeTSA 双时间戳锚定。提供 CPU 一致性检查脚本与 RTX 5090 上的 RunPod 重算模板；模型经 Ollama 可直接试玩。位级一致仅在同型号 GPU 上成立，独立第三方核验尚未发生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 37 个训练 segment 已在第二台 RTX 5090 上逐位重算
- SHA-256 哈希链加双时间戳锚定的训练记录
- CPU 一致性检查约 2 分钟；GPU 逐位验证约 1 小时
- 贡献规则要求不改位、测试篡改失败路径、fail closed

## 适用场景

- 自行重算某个训练 segment 验证模型来历
- 在 CPU 上校验发布权重与时间戳记录一致
- 研究确定性训练与可复现性的实现方式

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: When a model is published, you usually have to trust how it was made. OpenVerifiableLLM makes the
> L92: Training is deterministic (fixed seed, deterministic CUDA kernels, no TF32). Every step checks that
> L103: |`simple/`|All the code: `ovl.py` (train, verify, fork, chat) and the scripts around it|

## 星数曲线

```mermaid
xychart-beta
    title "AOSSIE-Org/OpenVerifiableLLM 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 46
    line [28, 29, 30, 31, 34, 35, 36, 37, 38, 44, 45, 45]
```

2026-12-03 28 → 2027-01-01 45（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0cf566e6a755` · [字段定义](../../DATASET.md)*
