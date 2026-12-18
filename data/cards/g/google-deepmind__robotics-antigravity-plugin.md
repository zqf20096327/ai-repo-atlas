# google-deepmind/robotics-antigravity-plugin

⭐ 582 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/google-deepmind/robotics-antigravity-plugin) · [官网](https://deepmind.google/models/gemini-robotics/) · 组织维护

**为 Google Antigravity 提供机器人仿真与实机操作的技能插件**

Google DeepMind 发布的机器人技能插件，将空间推理、多模态感知与代码生成接入机器人实时控制回路：agent 编写控制器代码，在 MuJoCo 仿真中测试，并可在真实机械臂上运行同一代码；也可仅用仿真、无需机器人硬件。通过 agy plugin install、git clone 手动复制或 npx skills add 三种方式安装，含七个 MuJoCo API 技能；调用 Gemini 感知模型的技能需设置 GEMINI_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一控制器代码可在 MuJoCo 仿真与真实机械臂上运行
- 支持纯仿真工作流，无需机器人硬件
- 含七个 MuJoCo API 技能（python/spec-editing/rendering 等）
- 覆盖感知、规划、控制、sim2real 与机器人 bring-up

## 适用场景

- 在 MuJoCo 中生成并测试机器人操作任务的仿真
- 为真实机械臂做快速硬件 bring-up 与闭环控制
- 用自然语言描述任务并让 agent 生成控制代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: The Robotics plugin brings frontier spatial reasoning, multimodal perception,
> L63: 2. Install the plugin directly from GitHub, or clone it into your local plugins
> L120:     └── robotics/                # Unified robotics plugin (perception, planning, control, sim2real, MuJoCo Studio

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/robotics-antigravity-plugin 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 14 --> 633
    line [65, 131, 170, 194, 215, 244, 287, 380, 416, 423, 441, 474, 498, 507, 515, 519, 523, 535, 547, 560, 561, 563, 569, 575, 579, 582]
```

2026-11-19 65 → 2026-12-18 582（+517）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b526301ffa66` · [字段定义](../../DATASET.md)*
