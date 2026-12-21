# ddshif/TALA

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ddshif/TALA) · [官网](https://ddshif.github.io/TALA/) · 个人维护

**科研用循环 Transformer 注意力架构：共享 token 潜变量压缩 KV 缓存**

TALA 是一种注意力机制与模型架构的实现及其配套训练/评测代码库：从 token 嵌入派生全栈共享的 KV Base 潜变量，配合紧凑的 Stage 潜变量在每层解码，跨层与递归复用。论文报告约 12× KV 缓存压缩与 28.4% 训练 FLOPs 降低（~450M 参数、20B tokens 设置）。仓库提供模型、训练、评测代码与论文配置，以 pip 可安装包形式发布，参考后端无需自定义 CUDA 扩展；校验环境为 Python 3.12、PyTorch 2.9.1、CUDA 13.0、NVIDIA A100 80GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全栈共享 token-derived KV Base + 紧凑 Stage 的双潜变量注意力设计
- ~12× KV 缓存压缩、28.4% 训练 FLOPs 降低（~450M/20B tokens）
- 提供 92 个 scaling 端点的论文配置与图表再生脚本
- 单模型单训练栈，由 resolved JSON 配置驱动全部实验

## 适用场景

- 复现论文中的固定深度预训练与 scaling 实验
- 以 TALA 配置训练自定义规模的语言模型
- 对比非循环标准注意力基线（MHA/GQA/MLA 等）的 KV 压缩表现

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L1: # TALA: Token-Anchored Latent Attention
> L17: - **~12× KV cache compression, 28.4% fewer training FLOPs, and better quality** than vanilla looped Transformers (~
> L113: The repository contains model, training, and evaluation code, result-free

## 星数曲线

```mermaid
xychart-beta
    title "ddshif/TALA 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-05 11 → 2026-12-21 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74bb72ac283a` · [字段定义](../../DATASET.md)*
