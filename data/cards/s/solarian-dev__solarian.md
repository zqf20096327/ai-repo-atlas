# solarian-dev/solarian

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/solarian-dev/solarian) · [官网](https://solarian.dev) · 组织维护

**给机器人开发者的 Python 框架：构建、仿真、训练并部署策略机器人**

开源 Python 机器人框架，覆盖硬件、仿真、遥操作、训练与部署全流程：机器人定义为模块化类（臂、夹爪、相机各为独立进程），内置逆/正运动学求解与 MuJoCo 仿真。采用 UMI 作为操作技能学习路径，演示来自手持夹爪，训练 ACT、diffusion 或 UMI 策略并在框架内回灌机器人。另提供围绕 VLM 的 Agentic Controller，把高层任务规划为对物理技能工具的调用，并有监测模型通过摄像头观察执行。以 PyPI 包发布，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UMI 策略路径：夹爪运动描述训练的技能可迁移到其他兼容臂
- 同一机器人类与 YAML 在 MuJoCo 仿真与真实硬件上运行
- Agentic Controller 接 Anthropic/OpenAI 或任何 OpenAI 兼容服务器，以技能为工具执行任务
- 插件机制：执行器、传感器、模块、技能均可安装并可用 CLI 创建

## 适用场景

- 训练机械臂抓放技能并在仿真与真机间复用
- 点击界面上物体与位置驱动机器人抓取放置（SAM 2 + TAPNext + UMI）
- 用聊天式高层指令让 VLM Agent 规划并调用机器人技能
- 为编码 Agent 提供离线文档与项目脚手架（AGENTS.md）

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: **Open-source Python framework to build, simulate, train and deploy AI robots, with open hardware that runs UMI poli
> L22: Solarian brings the developer experience of a modern Python library to robotics, and it is built around low level c
> L33: - **Recording, datasets, and training.** Record every camera and signal at its native rate, curate episodes, train 

## 星数曲线

```mermaid
xychart-beta
    title "solarian-dev/solarian 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 13 --> 41
    line [15, 19, 21, 23, 26, 27, 29, 34, 36, 37, 38, 39, 39]
```

2026-11-19 15 → 2026-12-18 39（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4584fd09fe0d` · [字段定义](../../DATASET.md)*
