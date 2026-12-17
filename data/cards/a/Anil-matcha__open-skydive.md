# Anil-matcha/open-skydive

⭐ 3,908 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Anil-matcha/open-skydive) · 个人维护

**语音与屏幕操作的桌面 Agent：说话让 Mac 完成任务**

开源语音与屏幕 Agent，支持 macOS、Windows 与 Linux：截取屏幕画面并听取用户指令（语音或文本），驱动鼠标键盘执行任务。工作原理是变化门控的降采样截图流送入规划模型，模型逐行输出命令，经安全门校验后在本机执行，循环直至完成。模型来源灵活：OpenAI/Anthropic/Google/OpenRouter/DeepSeek 的 API key、本机模型（ollama/lmstudio/vllm），或通过 Codex/Claude Code CLI 复用已有 ChatGPT/Claude 订阅。内置 dry-run、Esc 双击停止、危险操作确认等安全机制，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型后端：API key、本地模型（ollama/lmstudio/vllm）或订阅计划（Codex/Claude Code CLI）
- dry-run/Background/Drive 三种执行模式，另有只讲解不动手的 Guide 模式
- 安全门机制：Esc 双击停止、不可逆操作前询问、拒绝危险 shell 文本、密码字段不读取
- 无遥测，日志留在本机；提供 MCP 服务器供其他 Agent 调用

## 适用场景

- 用语音或一句话让电脑执行打开应用、搜索、滚动等操作
- 不想把屏幕内容发到云端时选本地模型运行
- 在执行前用 dry-run 预览 Agent 将要做的事
- 通过 MCP 让其他 Agent 复用桌面控制能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open Skydive is an open-source voice-and-screen agent. It watches your screen, listens to you (or reads what you typ
> L62: 1. A change-gated, downscaled stream of screenshots and your request go to the planner model.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `47d8c75e0784` · [字段定义](../../DATASET.md)*
