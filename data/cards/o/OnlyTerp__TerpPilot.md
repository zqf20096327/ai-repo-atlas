# OnlyTerp/TerpPilot

⭐ 684 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/OnlyTerp/TerpPilot) · [官网](https://onlyterp.github.io/TerpPilot/) · 个人维护

**面向 Windows 用户的开源语音助手，用语音操控本机应用**

TerpPilot 是面向 Windows 的开源语音助手：用户说出指令，它在后台操作已打开的应用与标签页、在屏幕上绘制图示、执行例程与提醒，并把任务转交给 Claude Code/Codex 等 agent。可接入 Claude/ChatGPT 订阅、API key 或本机模型服务器（Ollama/LM Studio/llama.cpp/vLLM）；本地语音加本机模型时输入不离开本机。高风险操作（发送/删除/购买）需用户确认。自称处于早期阶段，测试基于单台 PC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令驱动后台操控真实应用按钮，不打断鼠标使用
- 可配置云端（Claude/ChatGPT）或本地模型（Ollama/LM Studio/llama.cpp/vLLM）
- 短指令无需 AI 模型即可即时执行
- 通过 MCP 或命令行供自己的编码 agent 调用窗口操作

## 适用场景

- 语音操控 Windows 应用完成录入、表单填写等操作
- 全本地配置下保持语音与窗口输入不出本机
- 让编码 agent（Claude Code/Codex）代为设置并调用它

## 场景标签

`GUI 自动化` `语音 Agent` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L12: TerpPilot is an open source voice assistant for Windows that uses your PC with you. Say what you want: it answers, 
> L57: |**A model server**|**Your own model** in Ollama, LM Studio, llama.cpp or vLLM, and a voice on your PC. Which model

## 星数曲线

```mermaid
xychart-beta
    title "OnlyTerp/TerpPilot 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 115 --> 735
    line [166, 299, 370, 545, 652, 684]
```

2026-12-24 166 → 2026-12-30 684（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c2fef01db6f2` · [字段定义](../../DATASET.md)*
