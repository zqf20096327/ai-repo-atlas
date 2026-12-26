# Tencent-Hunyuan/UniRL

⭐ 1,077 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tencent-Hunyuan/UniRL) · [官网](https://unirl-project.github.io/unirl/) · 组织维护 · 中文 README

**多模态模型统一强化学习后训练框架：生成-打分-更新-同步权重**

面向开发者与研究人员的多模态模型 RL 后训练框架，覆盖扩散模型、AR 模型、统一模型与世界模型。核心机制为单一 RL 循环（生成样本、打分、计算优势、更新策略、同步权重回 rollout worker），基于 Ray DevicePool、FSDP、Transfer Queue 与 LoRA/全量权重同步的分布式运行时；训练入口由 Hydra 配置驱动，模型与算法两个维度独立组合，支持 SFT、异步、agentic 训练模式。安装依赖需参照 INSTALL.md，README 未给出完整依赖清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型与算法两维独立组合，覆盖扩散/AR/统一/世界模型多类模型
- 自研算法 Flow-DPPO、DRPO、CPPO 附教程与可运行 recipe
- 8 种训练路径：Diffusion RL、AR RL、SFT、Agentic RL、异步等
- 分布式运行时：Ray DevicePool、FSDP、Transfer Queue、LoRA/全量同步

## 适用场景

- 对图像/视频扩散模型做 RL 后训练
- 对 Qwen 等 LLM/VLM 运行 GRPO 类 token 级 RL
- 训练多轮工具调用的 agentic RL 策略
- 复现论文算法（Flow-DPPO/DRPO/CPPO）实验

## 场景标签

`强化学习` `微调` `多模态` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: UniRL — A Reinforcement Learning Framework for Unified Multimodal Models
> L25: UniRL applies one RL post-training loop — generate samples, score them, compute
> L31: UniRL is a layered, composable system. Each **training entrypoint** loads a

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/UniRL 星数(近 18 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1050 --> 1079
    line [1052, 1056, 1058, 1057, 1064, 1066, 1065, 1067, 1069, 1070, 1071, 1070, 1072, 1073, 1074, 1075, 1076, 1077]
```

2026-11-27 1,052 → 2026-12-26 1,077（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `438222209475` · [字段定义](../../DATASET.md)*
