# tlcdv/the_consciousness_ai

⭐ 117 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/tlcdv/the_consciousness_ai) · [官网](https://theconsciousness.ai) · 个人维护

**研究合成意识的模拟框架：以情绪稳态驱动 agent 行为**

开源研究框架，探究合成意识（synthetic awareness）的产生机制，理论基础为作者提出的 Functionalist Emergentism。架构包含多模态感知层（视觉卷积编码、Gammatone 听觉管线、体感通道）、Kuramoto 振荡绑定（AKOrN/KomplexNet 两种机制）、全局工作空间广播、PAD 情绪核心与 RSSM 世界模型。README 记录了已证实的实现局限（如 Dominance 恒为 0、某训练目标未修复工作记忆），并以实验结果文档的形式公开失败结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六层生物启发架构：感知、振荡绑定、全局工作空间、情绪核心、世界模型等
- 听觉管线含 Gamaton 滤波器组、双耳定位线索与 PAD 情绪声学特征提取
- 两种可选振荡绑定机制（AKOrN 默认 / KomplexNet），训练时切换
- 提供交互式架构图，节点带 git 校验的源码链接并可导出

## 适用场景

- 复现或扩展意识理论相关的模拟实验
- 研究全局工作空间与振荡绑定机制的实现方式
- 跟踪该项目公开的失败实验与设计决策记录

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L21: **The Consciousness AI** is a research framework investigating the emergence of synthetic awareness. Unlike traditi
> L55: The system is built on a biologically grounded architecture informed by Feinberg & Mallatt's neuroevolutionary theo
> L65: * **Visual Pathway (Spatial):** A 4-layer strided convolutional stack (`RetinotopicConvStack`) that keeps the retin

## 星数曲线

```mermaid
xychart-beta
    title "tlcdv/the_consciousness_ai 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 114 --> 118
    line [115, 116, 117, 116, 117, 117]
```

2026-11-25 115 → 2026-12-24 117（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4983baa23184` · [字段定义](../../DATASET.md)*
