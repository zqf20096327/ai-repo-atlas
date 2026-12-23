# rockywuest/pidog-embodiment

⭐ 26 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/rockywuest/pidog-embodiment) · 个人维护

**给机器人身体接上 AI 大脑的框架：语音理解并驱动硬件行动**

面向 SunFounder PiDog 等机器人硬件的开源框架，将运行 LLM 的'大脑'机器与驱动机体的'身体'机器经 HTTP 解耦：大脑侧提供语音转写（Vosk）、意图到动作映射、6 状态行为引擎；身体侧提供 REST API（20+ 端点）、舵机控制、人脸识别（SCRFD+ArcFace）与本地视觉（SmolVLM-256M via llama.cpp）。整体可作为 MCP server 被 Claude Code/Desktop 调用。支持 --mock 无硬件模式。body 服务只能在树莓派上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 暴露 10 个工具，Claude Code/Desktop 可作为机器人大脑
- 支持本地 Ollama 或零 LLM 关键词模式，无云依赖
- 本地视觉：SmolVLM-256M 经 llama.cpp 在机推理，含人脸识别
- Brain/Body 经 HTTP 解耦，适配任意机器人硬件适配器

## 适用场景

- 让 PiDog 机器人听懂德/法/英语语音指令并执行动作
- 用 Claude Desktop 通过 MCP 工具远程查看与控制机器人
- 无硬件时用 --mock 模式先体验完整链路

## 场景标签

`语音识别` `人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: > **The minimal LLM-robot bridge:** speak to a robot dog in German, French or English — it understands **locally** 
> L15: A complete open-source framework for connecting an **AI brain** (Raspberry Pi 5 / any computer) to a **robot body**
> L43: - **🔌 MCP Server (NEW)** — the whole robot as tools for Claude Code, Claude Desktop or any MCP client: *"take a pho

## 星数曲线

```mermaid
xychart-beta
    title "rockywuest/pidog-embodiment 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-07", "2026-12-23"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-24 24 → 2026-12-23 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `fbd8ce6d83f0` · [字段定义](../../DATASET.md)*
