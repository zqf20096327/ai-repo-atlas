# lucidrains/pi-zero-pytorch

⭐ 588 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lucidrains/pi-zero-pytorch) · 个人维护

**π₀ 机器人基础模型架构的 PyTorch 实现，供研究者使用**

lucidrains 对 Physical Intelligence 提出的 π₀ 机器人基础模型架构的非官方 PyTorch 复现：基于 Transfusion 简化结构，采用 flow matching 生成动作策略，参数分离（mmDIT 的 Joint Attention），构建在预训练视觉语言模型 PaliGemma 2B 之上。提供 π₁ 的连续优势条件与测试时 QGF 选项，支持通过 EFPO 类封装做在线强化学习，并附带基于 PiZeroSix 的 RECAP 交互式模拟器与轨迹标注工具。通过 pip 安装，附论文引用列表。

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

- 实现 π₀ 架构：flow matching 策略生成 + 参数分离的 Joint Attention
- 构建在预训练视觉语言模型 PaliGemma 2B 之上
- EFPO 类封装支持在线强化学习
- 附带 RECAP 交互式模拟器与轨迹标注工具（recap init/serve 命令）

## 适用场景

- 复现并研究 π₀ 视觉-语言-动作模型架构
- 在自定义环境中对机器人策略做在线强化学习微调
- 用 RECAP 模拟器生成和标注机器人轨迹数据

## 场景标签

`多模态` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L5: Implementation of π₀ the robotic foundation model architecture proposed by Physical Intelligence
> L7: Summary of this work would be that it is a simplified Transfusion (Zhou et al.) with influence from Stable Diffusion

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/pi-zero-pytorch 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-26", "2027-01-02"]
    y-axis "stars" 587 --> 590
    line [588, 589, 588, 588]
```

2026-12-04 588 → 2027-01-02 588（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4d1739cb854` · [字段定义](../../DATASET.md)*
