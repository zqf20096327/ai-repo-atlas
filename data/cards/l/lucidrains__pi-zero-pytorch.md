# lucidrains/pi-zero-pytorch

⭐ 589 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/lucidrains/pi-zero-pytorch) · 个人维护

**给研究者复现 π₀ 机器人基础模型架构的 PyTorch 实现**

Physical Intelligence 提出的机器人基础模型 π₀ 的 PyTorch 架构实现：以 Transfusion 为基础，采用 flow matching 生成策略、参数分离的 Joint Attention（源自 mmDIT），并构建在预训练视觉语言模型 PaliGemma 2B 之上。提供 π0 模型类与 EFPO 在线学习封装，需使用者自行提供训练环境。通过 pip 安装，README 主要内容为安装、用法示例与大量相关论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- π₀ 架构的 PyTorch 实现：flow matching 策略生成 + 参数分离 Joint Attention
- 构建在预训练视觉语言模型 PaliGemma 2B 之上
- 提供 EFPO 类封装以支持在线学习
- pip install pi-zero-pytorch 一行安装

## 适用场景

- 复现或研究 π₀ 机器人基础模型架构
- 在自己的机器人环境中做策略模型训练
- 基于 flow matching / VLA 思路做研究实验

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5: Implementation of π₀ the robotic foundation model architecture proposed by Physical Intelligence
> L7: Summary of this work would be that it is a simplified Transfusion (Zhou et al.) with influence from Stable Diffusion
> L28: $ pip install pi-zero-pytorch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/pi-zero-pytorch 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-20", "2026-12-10", "2026-12-13"]
    y-axis "stars" 587 --> 591
    line [589, 590, 588, 589, 589]
```

2026-11-14 589 → 2026-12-13 589（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ca15b60c0c30` · [字段定义](../../DATASET.md)*
