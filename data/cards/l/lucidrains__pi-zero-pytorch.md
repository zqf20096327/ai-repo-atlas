# lucidrains/pi-zero-pytorch

⭐ 589 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lucidrains/pi-zero-pytorch) · 个人维护

**π₀ 机器人基础模型架构的 PyTorch 独立实现库**

对 Physical Intelligence 提出的 π₀ 机器人基础模型架构的 PyTorch 实现：采用 Transfusion 式结构并引入 flow matching 生成策略、参数分离（mmDIT Joint Attention），构建在 PaliGemma 2B 预览视觉语言模型之上。提供 π0 模型类、可选 value expert（π₁ 连续优势条件与测试时 QGF）、以及用于在线学习的 EFPO 封装类，通过 pip 安装并以 Python 代码方式调用训练与动作采样接口。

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

- 实现 π₀ 架构：flow matching 策略生成与 mmDIT Joint Attention 参数分离
- 基于 PaliGemma 2B 预训练视觉语言模型构建
- 提供 EFPO 类封装支持在线强化学习
- 支持 value expert 选项与测试时 QGF 引导的动作采样

## 适用场景

- 复现或研究 π₀ 机器人操作策略模型的训练
- 在自定义机器人环境中做在线策略学习实验
- 基于视觉语言模型生成机器人动作轨迹

## 场景标签

`多模态` `模型训练` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L5: Implementation of π₀ the robotic foundation model architecture proposed by Physical Intelligence
> L7: Summary of this work would be that it is a simplified Transfusion (Zhou et al.) with influence from Stable Diffusion

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/pi-zero-pytorch 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-10", "2026-12-18"]
    y-axis "stars" 587 --> 591
    line [590, 588, 589, 589]
```

2026-11-19 590 → 2026-12-18 589（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `25b5b7e18ce8` · [字段定义](../../DATASET.md)*
