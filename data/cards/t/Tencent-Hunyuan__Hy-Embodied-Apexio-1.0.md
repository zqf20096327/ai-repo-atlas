# Tencent-Hunyuan/Hy-Embodied-Apexio-1.0

⭐ 34 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [官网](https://tairos.tencent.com/openSourceModels/hy-embodied-apexio-1.0) · 组织维护 · 中文 README

**机器人持续运行的分层具身智能架构与模型权重**

腾讯 Robotics X 与 Hy 团队发布的具身智能系统：分层架构包含常开感知-行动层（PerAction，nano/s/m 三档 0.47B–3.26B 模型）、按需认知层（Router 分流至 Sys1/Sys2）与反射执行层，通过预测误差与任务进度动态分配算力。提供 pip 安装的运行时、模拟闭环演示脚本、Hugging Face 预训练与后训练权重，支持 OpenAI 兼容 VLM 作为 Cognition-Sys2 接入；真实模型推理需 GPU 主机，DINOv3 视觉编码器为 gated 仓库需申请访问。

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

- 分层架构：常开 PerAction、按需认知（Sys1/Sys2 路由）、反射执行三层协作
- 0.47B–3.26B 的 nano/s/m PerAction 模型家族（单步动作 7.8–28.1 ms）
- 任意 OpenAI 兼容 VLM 或 agent harness 经 Cognition-Sys2 网关接入
- 支持 Policy Protocol v3 服务化与 LeRobot v3 数据集读取

## 适用场景

- 让机器人在开放环境中持续自主感知与执行操作
- 在 RoboTwin 2.0 等仿真基准上评估双臂操作策略
- 用自己的机器人数据对模型做后训练
- 用自己的 VLM 或策略替换默认认知/行动组件

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L14: For an embodied agent (an intelligent robot) to run continuously and autonomously in open environments, driven by e
> L35: - **PerAction (always-on, ≥ 15 Hz, `PerActionCore`):** one MoT backbone with a goal-blind **Perception Expert**, a 

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy-Embodied-Apexio-1.0 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 12 --> 36
    line [14, 16, 19, 25, 26, 27, 29, 30, 33, 34, 34]
```

2026-12-05 14 → 2026-12-19 34（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `07ef52e4151e` · [字段定义](../../DATASET.md)*
