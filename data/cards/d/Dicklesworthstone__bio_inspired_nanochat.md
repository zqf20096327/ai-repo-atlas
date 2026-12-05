# Dicklesworthstone/bio_inspired_nanochat

⭐ 62 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Dicklesworthstone/bio_inspired_nanochat) · 个人维护

**面向研究者的仿生结构改造版 Nanochat 训练/生成项目**

Nanochat 的研究分支，在 Transformer 注意力中引入仿生状态机制：缓存生成时突触前释放与恢复改变对各 key 的注意力偏置；训练侧提供可选 Hebbian 快权重写入与专家 split/merge 生命周期控制器，并包含 BDNF 元可塑性、双快慢权重、CaMKII 双稳态开关等 11+ 机制。各机制默认可关闭，状态图例区分 shipping/partial/aspirational。README 记录了 FineWeb/WikiText-2 基线对比与预注册实验结果，多数字效未达阈值。需 Python 3.14、PyTorch 2.9+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11+ 种仿生机制（Hill 动力学释放、Hebbian 快权重、MoE 生命周期、BDNF 元可塑性等），均带开关
- 可选 Rust CPU 与 Triton CUDA 融合内核加速 FP32 单查询解码
- 预注册实验协议与结果登记，含 matched evaluation 与 certificate-policy model card
- CMA-ES 系统性超参搜索计划（Phase 1 接入 10 个参数）

## 适用场景

- 研究仿生机制对注意力与语言建模损失的影响
- 在少量 GPU 上做小规模训练与消融实验
- 复现或扩展带预注册决策规则的机制对照实验

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L9: This research fork of Nanochat adds state to Transformer attention. During cached generation, release and recovery c
> L27: - ✅ **Core Synaptic Mechanisms** — presynaptic release (faithful Hill dynamics), online Hebbian fast-weights (opt-i

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/bio_inspired_nanochat 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 61 --> 64
    line [62, 63, 62, 62]
```

2026-11-02 62 → 2026-12-05 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `12bac8b854ee` · [字段定义](../../DATASET.md)*
