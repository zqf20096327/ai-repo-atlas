# google-deepmind/robotics-antigravity-plugin

⭐ 622 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/google-deepmind/robotics-antigravity-plugin) · [官网](https://deepmind.google/models/gemini-robotics/) · 组织维护

**给 Antigravity agent 加机器人仿真与真机技能的插件集**

Google DeepMind 发布的五款 Google Antigravity agent 插件：Robotics Overview（导览与 demo 打包分享）、Robotics Simulation (MuJoCo)（建场景、训练策略、测试控制器）、Robotics Planning & Control（机械臂校准、运动规划，含 SO-101、I2RT YAM、XLeRobot、Franka Research 3 Duo 安装指南）、Human-Robot Interaction（从视频教手势，Gemini 对比动作）、Robotics Hardware Design（设计可 3D 打印零件）。经 agy CLI、npx 或 git clone 安装；调用 Gemini API 的技能需设置 GEMINI_API_KEY；无实体机器人也可使用仿真部分。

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

- 五个插件覆盖仿真、规划控制、人机交互与硬件设计
- MuJoCo Studio 实时查看器（需 Python 3.11+ 与 mujoco>=4.0.1）
- real-to-sim-to-real：同一控制器先在 MuJoCo 验证再部署真机
- 支持 agy CLI、npx 单技能安装与 git clone 手动安装三种途径

## 适用场景

- 在 MuJoCo 中迭代机械臂控制器后部署到真实机械臂
- 让 agent 根据视频片段教 Nao 机器人模仿手势
- 设计并仿真验证可 3D 打印的夹具与机器人零件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: for your 3D printer. These five plugins give your agent the skills and scripts
> L14: Robotics Overview helps you choose plugins and share demos. Robotics Simulation (MuJoCo) tests controllers, Robotic
> L108: Set `GEMINI_API_KEY` in your environment for the video comparison and other

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/robotics-antigravity-plugin 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 207 --> 657
    line [244, 287, 380, 416, 423, 441, 474, 498, 507, 515, 519, 523, 535, 547, 560, 561, 563, 569, 575, 579, 582, 588, 592, 597, 604, 611, 620]
```

2026-11-25 244 → 2026-12-24 620（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e17f4f2399f2` · [字段定义](../../DATASET.md)*
