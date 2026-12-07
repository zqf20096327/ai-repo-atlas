# waltstephen/CaPtain

⭐ 157 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/waltstephen/CaPtain) · 个人维护

**机器人 Code-as-Policy agent 的全开源后训练管线（SFT+RL）**

提供将小型开源视觉-语言模型后训练为机器人操作 agent 的完整流程：CaPtain-Harness 沙箱 Python 会话含 22 个底层能力原语与 finish()，每步返回文本回执；SFT 训练接口调用，多轮 RL 引入物理 critic——读取特权仿真状态为每次模型请求打分，测试时移除。开源 SFT 数据、模型权重（CaPtain-4B，Qwen3.5-4B）、训练代码与 RL 基础设施。面向机器人学习研究者，需 Linux + NVIDIA GPU，训练需 2×8 或 16 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CaPtain-Harness：沙箱 Python 会话 + 22 个感知/运动原语，统一 API 覆盖 LIBERO、RoboTwin 2.0 等多个基准与真机
- RL 物理 critic：基于特权仿真状态的 per-request credit，测试时移除
- 开源 SFT 数据、权重、训练代码与 RL 流式 rollout 基础设施
- CaPtain-4B 本地两块消费级 GPU 运行，OpenAI-compatible 策略端点可换前沿模型

## 适用场景

- 复现论文中的 LIBERO 系列 SFT/RL 评测结果
- 在 LIBERO、RoboTwin、SimplerEnv 等基准上评估自己的模型或 checkpoint
- 接入真实机械臂（SO-101/XR1）运行同一策略 API
- 给新机器人或新基准编写 harness 适配器

## 场景标签

`模型评测` `多模态` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L18: VLMs fail outright. CaPtain post-trains a small open vision-language model into a robot-use agent that makes every
> L24:  same API runs on LIBERO, LIBERO-PRO / Plus / MAX, RoboTwin 2.0, RoboDojo, SimplerEnv, CaP-Bench and real robots.
> L116: Linux x86_64 with NVIDIA GPUs (EGL for MuJoCo; Vulkan for the SAPIEN / Isaac Sim transfer benchmarks), `bubblewrap

## 星数曲线

```mermaid
xychart-beta
    title "waltstephen/CaPtain 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 19 --> 169
    line [31, 87, 93, 94, 96, 97, 100, 102, 104, 110, 112, 116, 119, 123, 124, 130, 137, 138, 142, 144, 148, 151, 152, 153, 154, 157]
```

2026-11-02 31 → 2026-12-07 157（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cbf7e3464efa` · [字段定义](../../DATASET.md)*
