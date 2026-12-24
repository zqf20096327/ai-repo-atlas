# OnlyTerp/TerpPilot

⭐ 299 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OnlyTerp/TerpPilot) · 个人维护

**Windows 开源语音助手：说话即可操控你的电脑与应用**

面向 Windows 11 的开源语音助手，通过语音指令在已打开的应用和标签页中点击真实按钮、在屏幕上绘图讲解，并可将任务转交给 Claude Code/Codex 等代理。运行后端可选 Claude/ChatGPT 订阅、API key 或本地显卡模型（Ollama/LM Studio/llama.cpp/vLLM）；本地模型+本地语音时数据不出本机。读取窗口控件名而非仅靠截图，代码而非模型决定哪些操作需确认，发送/删除/安装等操作前等待用户批准。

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

- 本地模型+本地语音路径下数据完全不出本机
- 读取窗口控件名为主、截图为辅，可后台操作
- 敏感操作（发送/购买/删除/安装）由代码强制先确认
- 各组件（大脑/语音/耳朵/插件）经 setup.toml 可替换

## 适用场景

- 用语音让它在订单、表单等应用里代为输入和点击
- 全离线环境下用本地显卡模型操控电脑
- 把自己的代理（Claude Code/Codex）通过 MCP 接入窗口操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: TerpPilot is an open source voice assistant for Windows that uses your PC with you. Say what you want: it answers, 
> L51: |**A graphics card**|**Your own model** in Ollama, LM Studio, llama.cpp or vLLM, and a voice on your PC. Which mode


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7de43f1998c2` · [字段定义](../../DATASET.md)*
