# ddshif/TALA

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ddshif/TALA) · [官网](https://ddshif.github.io/TALA/) · 个人维护

**面向研究人员和开发者的KV缓存压缩注意力架构，含训练/评估代码与预训练模型**

TALA（Token-Anchored Latent Attention）是一种注意力机制：每个token提供一个跨层共享的Base latent，每次层访问附加小型Stage，层通过专属投影组合二者生成各自KV。提供循环、非循环与滑窗（+SWA）三种变体的模型、训练与评估代码，含论文解析配置、FineWeb-Edu数据打包脚本与benchmark表格。提供1.2B与450M量级预训练checkpoint（Apache-2.0，托管于Hugging Face），可加载推理。运行环境指定Python 3.12、PyTorch 2.9.1+（FlexAttention需2.5+）、CUDA 13.0与A100 80GB。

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

- 跨层共享token派生KV latent，1.2B循环模型上KV存储降至55.6 KiB/token
- 三种变体：循环全历史、非循环单遍、循环+64-token滑窗
- 提供可复现训练栈：DDP多机多卡、BF16、WSD调度、原子checkpoint与续训
- 提供已解析论文JSON配置、数据准备脚本与评估脚本

## 适用场景

- 我想复现论文中循环Transformer的长上下文训练与评估
- 我想下载预训练TALA checkpoint直接做文本生成推理
- 我想在自建语料上按解析配置训练不同规模的TALA模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3:  Breaking the KV Cache Bottleneck in Looped Transformers with Shared Token Latents
> L116: The repository contains model, training, and evaluation code, resolved
> L127: The validated environment is Python 3.12, PyTorch 2.9.1, CUDA 13.0, and

## 星数曲线

```mermaid
xychart-beta
    title "ddshif/TALA 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-16", "2026-12-19", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 18, 19, 19]
```

2026-12-05 11 → 2027-01-02 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ad9981aa58ef` · [字段定义](../../DATASET.md)*
