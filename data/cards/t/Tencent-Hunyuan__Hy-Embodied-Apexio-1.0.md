# Tencent-Hunyuan/Hy-Embodied-Apexio-1.0

⭐ 39 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [官网](https://tairos.tencent.com/openSourceModels/hy-embodied-apexio-1.0) · 组织维护 · 中文 README

**机器人的分层常驻感知-行动具身智能架构与模型运行时**

腾讯 Robotics X、福田实验室与混元团队发布的具身智能架构与代码/权重发布：PerAction 常驻层持续感知环境与机器人内部状态、执行动作并预测后果，按需 Cognition 层处理复杂任务的理解推理与规划，反射执行层处理高频本体控制；系统依据预测误差与任务进度在各层间动态分配能力。提供 nano/s/m 三个规模的 PerAction 模型（0.47B–3.26B），支持通过 Cognition-Sys2 网关接入任意 OpenAI 兼容 VLM，附无 GPU 的本地模拟闭环演示与编码 agent 操作指南。预训练权重需向 DINOv3 门控仓库申请访问。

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

- 三层架构：常驻 PerAction、按需 Cognition、反射执行，由预测误差与任务进度协调
- nano/s/m PerAction 模型家族（0.47B–3.26B，单步动作 7.8–28.1 ms）
- 任意 OpenAI 兼容 VLM/agent 经 Cognition-Sys2 网关接入
- 提供无 GPU 的本地模拟闭环演示与 Cursor/Claude Code/Codex 指南

## 适用场景

- 在仿真环境中体验完整的感知-行动闭环运行时
- 为自有机器人加载并适配预训练 PerAction 检查点
- 通过编码 agent 按指南完成部署、后训练或评测复现
- 用自有 VLM 替换 Cognition-Sys2 进行任务规划

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L14: For an embodied agent (an intelligent robot) to run continuously and autonomously in open environments, driven by e
> L27: - **Any Agent as Cognition-Sys2:** Any OpenAI-compatible VLM or agent harness connects through the Cognition-Sys2 g

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy-Embodied-Apexio-1.0 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 41
    line [14, 16, 19, 25, 26, 27, 29, 30, 33, 34, 35, 37, 39, 39]
```

2026-12-05 14 → 2026-12-25 39（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `35c725fdfbba` · [字段定义](../../DATASET.md)*
