# lucidrains/AMIE-pytorch

⭐ 81 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/AMIE-pytorch) · 个人维护

**复现 Google DeepMind AMIE 对话式诊断 AI 框架的 PyTorch 实现**

对论文《Towards Conversational Diagnostic AI》及其后续 ResidencyRL 的 PyTorch 实现，属于 lucidrains 的论文复现系列。AMIE 部分提供多智能体自博弈组件（病例生成器、患者/医生智能体、主持人、批评者）与内外层自博弈循环（含 SFT 与可选 DPO）；ResidencyRL 部分提供 4 阶段临床场景生成管线、最多 60 轮的多轮远程医疗模拟环境、26 子轴临床自动评分器与 GRPO 在线优化。通过 Pydantic AI 接入 Gemini/OpenAI 等驱动模拟器，对本地 LoRA 策略模型进行端到端训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AMIE 多智能体自博弈（患者/医生/主持人/批评者）与 SFT+DPO 训练循环
- ResidencyRL：4 阶段临床场景生成 + 60 轮多轮问诊环境 + 26 子轴自动评分器
- 通过 Pydantic AI 使用 Gemini/OpenAI API 驱动模拟器与自动评分
- GRPOLoss 在线多轮强化学习优化本地 LoRA 策略模型

## 适用场景

- 研究对话式诊断 AI 的自博弈训练机制
- 搭建多轮临床问诊模拟环境做强化学习实验
- 在本地 LoRA 模型上复现论文训练流程

## 场景标签

`多智能体` `强化学习` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L5: Implementation of AMIE (Towards Conversational Diagnostic AI) and its follow-up ResidencyRL: Reinforcement Learning 
> L8: - **AMIE**: multi-agent self-play (`ClinicalVignetteGenerator`, `PatientAgent`, `DoctorAgent`, `Moderator`, `Critic`
> L9: - **ResidencyRL**: 4-stage clinical scenario generation pipeline (US demographics, Big Five traits, 81 presenting co

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/AMIE-pytorch 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-12-21 80 → 2026-12-26 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9e55a7704a44` · [字段定义](../../DATASET.md)*
