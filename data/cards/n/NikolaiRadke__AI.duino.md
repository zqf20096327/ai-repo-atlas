# NikolaiRadke/AI.duino

⭐ 65 · JavaScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/NikolaiRadke/AI.duino) · [官网](http://www.monstermaker.de) · 个人维护

**给 Arduino IDE 开发者接入多家 AI 的编程助手插件**

AI.duino 是 Arduino IDE 2.X 的插件，将 Claude、ChatGPT、Gemini、Mistral 等云 API 及 LM Studio、Ollama 等本地后端接入 IDE。功能包括代码优化、代码解释、自动注释、编译错误分析、串口输出调试、AI 聊天、自定义 Agent 与内联补全；V2.6.0 起支持 Agentic Coding，AI 可直接读写项目文件并自主编译验证，但需额外安装对应 CLI 软件。安装提供 Windows/Linux/macOS 安装脚本与手动拷贝方式，VS Code 版可从市场安装；API key 为必需项。V2.8.0 为最后一个功能版本，后续功能转移至 Agentuino。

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

- 集成 Claude/ChatGPT/Gemini/Mistral 等云 API 与 LM Studio/Ollama 本地后端
- Agentic Coding：AI 直接读写项目文件并自主编译修复错误
- 支持 36 种界面语言（locale 由 Claude Opus 生成），可自定义 xx.json
- 任意 OpenAI 兼容 API 的本地服务器（llama.cpp、vLLM 等）可自动检测接入

## 适用场景

- 在 Arduino IDE 内直接解释和优化嵌入式代码
- 让 AI 分析编译错误与串口输出辅助调试
- 通过本地 Ollama/llama.cpp 服务器离线使用 AI 功能

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2: # 🤖 AI.duino - AI assistant for Arduino IDE 2.X
> L6: Since **V2.6.0**, AI.duino supports full Agentic Coding: Unlike traditional AI chat, Agentic Coding allows the AI to

## 星数曲线

```mermaid
xychart-beta
    title "NikolaiRadke/AI.duino 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-25", "2026-11-30", "2026-12-03"]
    y-axis "stars" 58 --> 66
    line [60, 59, 61, 62, 63, 64, 65, 65]
```

2026-10-31 60 → 2026-12-03 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `54880d33abfd` · [字段定义](../../DATASET.md)*
