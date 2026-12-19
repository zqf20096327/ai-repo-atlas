# Rikinshah787/open-skydive

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Rikinshah787/open-skydive) · [官网](https://rikinshah787.github.io/open-skydive/) · 个人维护

**macOS 开源实时计算机操作 agent，语音指挥电脑自动执行任务**

以 Rust 编写的 macOS 实时 computer-use agent：用户语音或文字下达指令，程序读取屏幕并执行鼠标点击、键盘输入等操作，可展示每一步过程。内含三个引擎：通用 agent loop（任意聊天模型）、实验性 Live 全双工语音通话（Gemini Live / OpenAI Realtime）、本地 reflex 引擎（无模型参与、42 ms 反应）。支持本地模型（Ollama/LM Studio/vLLM）或托管 API，内置 12 个技能并支持 SKILL.md 自定义与 MCP 服务器工具；敏感步骤倒计时确认，屏幕/音频默认不落盘。需 Rust 1.85+、macOS 12.3+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文字指令驱动模型读取屏幕并执行鼠标键盘操作
- reflex 本地引擎无需模型回路，毫秒级反应
- 支持 Ollama/LM Studio/vLLM 本地模型及 OpenAI 兼容托管服务
- 12 个内置技能与 MCP 服务器工具接入

## 适用场景

- 口头指挥电脑完成发消息、整理文件等操作
- 本地模型运行使屏幕数据不出本机
- 接入 MCP 服务器扩展 agent 可用工具
- 需要快速反应的点击类任务交给本地 reflex 引擎

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An open-source, real-time computer-use agent for macOS, written in Rust.**
> L4: Talk or type. It sees your screen, moves the mouse, clicks, types, talks back, and shows you what it is doing.
> L197: |**Agent loop**|about a second per step|multi-step tasks: “reply to Sam”, “rename these files”|any chat model (vis

## 星数曲线

```mermaid
xychart-beta
    title "Rikinshah787/open-skydive 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 36
    line [5, 17, 31, 34]
```

2026-12-16 5 → 2026-12-19 34（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e826aaf8ca95` · [字段定义](../../DATASET.md)*
