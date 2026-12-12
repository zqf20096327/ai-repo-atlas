# dimensionalOS/dimos

⭐ 4,815 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**给开发者的机器人 agent 运行时：用自然语言控制实体机器人**

开源机器人操作系统，提供运行时、SDK 与 CLI，原生支持导航、操作、感知、空间记忆与 agentic 控制等原语，覆盖四足、人形、机械臂、无人机等硬件平台。agent 通过工具调用原语完成经典任务，同时可搭配 VLA/LLM 执行学习策略；支持 MuJoCo 仿真、录制回放、浏览器/Quest 远程遥操作，以及通过 MCP 接入 Claude Code、Cursor、Codex 等编码 agent。提供官方安装脚本、NixOS 支持与按 extras 划分的可选依赖（drone、manipulation 等），README 未给出 Windows 平台说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/MCP 控制四足、人形、机械臂、无人机等硬件
- 支持 MuJoCo 仿真、录制会话回放与真实机器人三种运行方式
- dimTELE 浏览器/Quest 遥操作，机器人外呼 broker 免开端口
- Library 形式可用，模块经 Blueprints 组合，传输层支持 Zenoh/LCM/DDS/ROS 2

## 适用场景

- 无需实体硬件，先在仿真或回放中体验四足导航与 agentic 控制
- 用本地 Ollama LLM 驱动机器人的 agentic 行为
- 通过浏览器或 Quest 头显远程遥操作家里的机器人
- 以 Python 库形式编写模块并连接机器人的图像流与 LLM agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L32: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L102: Paste this into Claude Code, Cursor or Codex. It installs DimOS and plays back a recorded robot session.
> L233: A blueprint example that connects the image stream from a robot to an MCP-backed LLM agent for reasoning and actio


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `dd93ae0f672b` · [字段定义](../../DATASET.md)*
