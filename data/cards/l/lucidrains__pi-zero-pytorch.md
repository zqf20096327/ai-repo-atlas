# lucidrains/pi-zero-pytorch

⭐ 588 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/pi-zero-pytorch) · 个人维护

**π₀ 机器人基础模型架构的 PyTorch 复现，供研究训练使用**

对 Physical Intelligence 提出的 π₀ 机器人基础模型架构的 PyTorch 实现：在 PaliGemma 2B 预训练视觉语言模型之上，采用 flow matching 生成策略动作，参数分离设计源自 mmDIT 的 Joint Attention。提供 π₁ 风格的连续优势条件与测试时 QGF 采样开关（has_value_expert），并内置 EFPO 类支持在线强化学习。附带基于 PiZeroSix 的 RECAP 交互式模拟器与轨迹标注工具。以 Python 包形式发布，提供训练与动作采样示例代码。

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

- π₀ 架构实现：flow matching 策略生成 + PaliGemma 2B 底座
- has_value_expert 开关支持连续优势条件与测试时 QGF
- EFPO 类封装支持在线学习，需自备环境
- RECAP 交互式模拟器与轨迹标注工具（recap init/serve）

## 适用场景

- 复现或研究 π₀ 视觉-语言-动作模型架构
- 在自备环境中对策略模型做在线强化学习微调
- 用 RECAP 模拟器标注轨迹并构建机器人数据集

## 场景标签

`多模态` `模型训练` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L5: Implementation of π₀ the robotic foundation model architecture proposed by Physical Intelligence
> L7: Summary of this work would be that it is a simplified Transfusion (Zhou et al.) with influence from Stable Diffusion

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/pi-zero-pytorch 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-26", "2026-12-27"]
    y-axis "stars" 587 --> 590
    line [588, 589, 588, 588]
```

2026-11-28 588 → 2026-12-27 588（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `44a27d024eeb` · [字段定义](../../DATASET.md)*
