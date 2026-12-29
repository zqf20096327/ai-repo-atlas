# Tencent-Hunyuan/UniRL

⭐ 1,079 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/Tencent-Hunyuan/UniRL) · [官网](https://unirl-project.github.io/unirl/) · 组织维护 · 中文 README

**对多模态生成模型做 RL 后训练的统一框架**

UniRL 提供一套 RL 后训练循环——生成样本、打分、计算优势、更新策略并回同步权重到 rollout worker——覆盖扩散、自回归与统一多模态模型家族。系统分层组合：训练入口加载 Hydra 配置并创建对应 trainer，协调可插拔的 rollout 引擎、算法、模型包与奖励服务，底层依赖 Ray DevicePool、FSDP、Transfer Queue 及 LoRA/全量权重同步。提供 SFT、agentic、异步训练等 8 条训练路径与逐步教程配方。依赖安装见 INSTALL.md。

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

- 统一 RL 后训练循环覆盖扩散/AR/统一多模态模型
- 团队提出 Flow-DPPO、DRPO、CPPO 三种算法并附教程
- 8 条训练路径：Diffusion RL、AR RL、SFT、agentic、异步等
- 多轮工具调用 agentic 工作流，奖励服务打分

## 适用场景

- 对图像/视频扩散模型做 RL 后训练
- 对 LLM/VLM 做 GRPO 类 token 级强化学习
- 训练多轮工具调用的 agentic 模型
- 异步重叠 rollout 与训练的多节点训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L1: UniRL — A Reinforcement Learning Framework for Unified Multimodal Models
> L27: UniRL applies one RL post-training loop — generate samples, score them, compute
> L33: UniRL is a layered, composable system. Each **training entrypoint** loads a

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/UniRL 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1055 --> 1081
    line [1058, 1057, 1064, 1066, 1065, 1067, 1069, 1070, 1071, 1070, 1072, 1073, 1074, 1075, 1076, 1077, 1078, 1079, 1079]
```

2026-11-30 1,058 → 2026-12-29 1,079（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9426a31edb89` · [字段定义](../../DATASET.md)*
