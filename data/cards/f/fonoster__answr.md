# fonoster/answr

⭐ 37 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fonoster/answr) · [官网](https://fonoster.com) · 组织维护

**语音 AI agent 的预编译器与运行时，通话前完成 LLM 工作**

面向语音 AI agent 开发者的工具链：编译阶段把 agent.yaml 中的提示词、工具与评测一次性编译成 .answr 文件（内含预设回答）；运行时用 265-349 MB 的本地小模型识别来电者意图并播放预录回答，仅在对话超出覆盖范围时调用在线 LLM。提供 OpenAI 风格的 Chat Completions 与 Realtime API，支持 CLI 运行、脚本化评测（answr eval）与无 LLM 的 answr-fake 测试，可与 Pipecat 连接实现浏览器语音通话。官方标注为实验性，原型测试显示延迟与成本下降但完成率低于常规管线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译期完成 LLM 工作，生成单个 .answr 交付文件（格式公开，任何运行时可支持）
- 运行时用本地小模型匹配意图，仅对话超出映射范围时由在线 LLM 接管
- 内置 eval 评测与 answr-fake 脚本化测试引擎
- 提供 OpenAI 风格 Chat Completions / Realtime API

## 适用场景

- 为牙科前台、预约等任务型语音 agent 预编译回答，降低通话延迟与成本
- 通过 Pipecat 在浏览器里与语音 agent 对话
- 用脚本通话和模拟来电者测试 agent 行为

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: # Ahead-of-Time compiler and runtime for Voice AI agents.
> L113: - **A server that fits your stack.** OpenAI-style APIs: Chat Completions for text, and Realtime for speech.
> L256: Answr is part of Fonoster, and is built to be used on its own.

## 星数曲线

```mermaid
xychart-beta
    title "fonoster/answr 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 39
    line [12, 14, 37]
```

2026-12-26 12 → 2026-12-28 37（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `169321c83a38` · [字段定义](../../DATASET.md)*
