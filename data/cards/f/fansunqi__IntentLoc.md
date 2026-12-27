# fansunqi/IntentLoc

⭐ 4 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/fansunqi/IntentLoc) · [官网](https://intentloc.vercel.app/) · 个人维护

**GUI 截图定位检测模型：把意图指令定位到点击坐标**

ICLR'27 论文 IntentLoc 的官方实现：将 GUI grounding 从坐标生成重构为意图级目标检测，用 VLM 隐层状态作为语义查询，经 Crosshair Attention 解码器逐层缩小定位范围，DCAR 直接读出交叉注意力 logits 得到 patch 分布，推断时取最高分连通域加权质心作为点击点。面向 GUI agent 研究者，提供两个基于 Qwen2.5-VL 的 checkpoint、推理脚本、ScreenSpot-Pro 评测与两阶段训练流程，并附 Atypical-GUI-Bench 基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Crosshair Attention 逐层引导交叉注意力定位小目标 GUI 元素
- DCAR 直接读出注意力 logits 生成 patch 分布，单次前向推理
- 发布 IntentLoc-GUI-7B 与 IntentLoc-Embodied-3B 两个 checkpoint 及训练数据
- 附 Atypical-GUI-Bench（1,000 样本）鲁棒性基准

## 适用场景

- 让 GUI agent 根据自然语言指令在截图中定位点击点
- 复现论文的 ScreenSpot-Pro 评测与训练流程
- 评测 GUI grounding 模型在非典型视觉场景下的泛化能力

## 场景标签

`GUI 自动化` `目标检测` `模型评测` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L32: understanding. We therefore propose **IntentLoc**, an intent-level object detection model that uses
> L39: into an agentic framework with a VLM planner, our approach improves success on end-to-end GUI tasks.
> L72: (DCAR) to produce the output patch distribution. At inference, patches above `0.3 × max` are grouped

## 星数曲线

```mermaid
xychart-beta
    title "fansunqi/IntentLoc 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-27 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f6e2d7f71aa` · [字段定义](../../DATASET.md)*
