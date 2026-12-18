# GetSoloTech/solo-cli

⭐ 302 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/GetSoloTech/solo-cli) · [官网](https://getsolo.tech/) · 组织维护

**物理 AI 开发者的终端 CLI：校准、遥操作、录制、训练与部署机器人策略**

面向 SO100/SO101、Koch、RealMan、I2RT YAM 等机械臂的一体化命令行工具，覆盖电机设置、关节校准、遥操作、LeRobot 数据集录制、SmolVLA/ACT/PI0/PI0.5/GR00T 策略训练与上臂推理。提供 34 个带 JSON schema 与 SHA-256 摘要的确定性技能（IK、轨迹、抓取、导航、安全检查），可作为 LLM agent 的工具或 HTTP 服务。模型服务由 solo-router/solo-swarm 承担，solo-cli 本体不再启动模型服务器。要求 Python 3.12+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六条命令完成机械臂从开箱到策略推理（calibrate/teleop/record/train/inference）
- 34 个确定性物理 AI 技能，每次调用返回可重放的 SHA-256 摘要
- solo skills tools 输出 OpenAI tools 数组供 function calling 使用
-  workshops 模块以带脚本课程形式内置随 CLI 分发

## 适用场景

- 在终端里完成机械臂标定、示教录制与策略训练全流程
- 让 LLM agent 通过确定性技能驱动机械臂执行动作
- 按 workshop 模块在家学习 Physical AI 的各环节操作

## 场景标签

 · 领域:机器人/物理 AI 开发工具

## 证据(README 行号)

> L7: **Calibrate, teleoperate, record, train and deploy robot policies, pull robots, models, skills and hands-on workshop
> L42: formats, training scripts and, now, LLM agents that want to drive the robot. Solo CLI puts the whole loop behind on
> L203: Running LLMs and VLMs (vLLM, Ollama, llama.cpp, SGLang), routing between them and the cloud, and sharing GPUs is

## 星数曲线

```mermaid
xychart-beta
    title "GetSoloTech/solo-cli 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-18"]
    y-axis "stars" 301 --> 304
    line [303, 302, 302]
```

2026-11-19 303 → 2026-12-18 302（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cca8dee4f880` · [字段定义](../../DATASET.md)*
