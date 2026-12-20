# 199-biotechnologies/gemma-4-abliterated

⭐ 23 · Python · NOASSERTION · 推送 2026-11-01 · [GitHub](https://github.com/199-biotechnologies/gemma-4-abliterated) · [官网](https://paperfoot.si) · 个人维护

**Gemma 4 31B 去审查权重与 abliteration 流水线，本地运行于 Apple Silicon**

提供对 google/gemma-4-31b-it 的 abliteration 处理：逐层计算拒绝方向并对 embed/o_proj/down_proj 权重做正交化，再经 MLX 4-bit 量化发布到 HuggingFace。仓库含四阶段流水线脚本 abliterate.py（支持断点续跑）与 100 提示评估套件（50 能力 + 50 拒绝，正则双检测分类）。推理需 Apple Silicon 20GB+ 统一内存，跑完整流水线需 64GB；另提供 GGUF/vLLM 转换路径供 NVIDIA GPU 使用。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐层（60 层）计算拒绝方向替代单一全局方向
- 权重因子 1.0 的保守处理，附 100 提示能力/拒绝评估套件
- MLX 4-bit 量化权重可在 Apple Silicon 20GB+ 内存运行
- 流水线支持断点续跑与分片处理以控制内存

## 适用场景

- 在 Mac 上本地加载 4-bit 去审查版 Gemma 4 推理
- 复现或改进对 Gemma 系列模型的 abliteration 流程
- 用自带测试套件评估模型的拒绝行为与能力保持

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: ### The first quality-preserving abliteration of Google's Gemma 4 31B. Full guardrail removal. Zero intelligence los
> L46: model, processor = load("199-biotechnologies/gemma-4-31b-abliterated-mlx-4bit")
> L131: |Running abliteration pipeline|64 GB|Processes bf16 shards + activations|

## 星数曲线

```mermaid
xychart-beta
    title "199-biotechnologies/gemma-4-abliterated 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a8cb49143907` · [字段定义](../../DATASET.md)*
