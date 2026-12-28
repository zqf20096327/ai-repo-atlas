# kstevica/captain-claw

⭐ 210 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/kstevica/captain-claw) · [官网](https://captain-claw.com) · 个人维护

**自托管多智能体平台：编排团队、记忆、编码流水线与语音设备**

Python 编写的自托管多智能体平台（MIT 许可），提供 7 种编排模式、6 层共享记忆、132 个预置 agent 原型、91 个内置工具与 Code 编码流水线（计划→构建→独立评审→提交 git）。支持通过 BotPort 让多台设备的 Flight Deck 互相借用 agent，面向团队提供 kiosk 模式与管理控制台，可通过 Web、WhatsApp、Telegram、M5Stack/Waveshare 语音设备交互。支持任意主流 LLM 提供商，或用 Ollama 全本地运行；提供匿名化与 data room 处理隐私数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种编排模式（集成、协作黑板、评审委员会等）与 6 层跨会话共享记忆
- Code 编码流水线：计划→构建→3 个独立评审→修复，每阶段一次 git 提交
- 匿名化令牌化隐私数据，data room 让模型读文件不见人名
- 多端接入：Web、WhatsApp、Telegram、Meta Ray-Ban HUD、M5Stack/Waveshare 语音设备

## 适用场景

- 让一支专业化 agent 团队分工完成软件构建与评审
- 通过定时任务（First Mate）让 agent 长期执行并自查目标完成度
- 在本地用 Ollama 运行不依赖云端的 agent 服务
- 给客户或班级提供无需注册的公开 agent 页面

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: > Most AI tools give you one agent in a chat box. Captain **Flight Deck** is a multi-agent command center: spawn sp
> L33: - **🔌 Plugs into anything.** Give your CRM, shop or monitoring its own key and it talks to an agent over a WebSocke

## 星数曲线

```mermaid
xychart-beta
    title "kstevica/captain-claw 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-28"]
    y-axis "stars" 200 --> 211
    line [201, 202, 203, 204, 208, 209, 210, 210]
```

2026-11-29 201 → 2026-12-28 210（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fc58fa977816` · [字段定义](../../DATASET.md)*
