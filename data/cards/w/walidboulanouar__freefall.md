# walidboulanouar/freefall

⭐ 1,577 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/walidboulanouar/freefall) · 个人维护

**macOS 语音+屏幕 agent：说出需求即自动操作界面**

面向 macOS 用户的语音与屏幕 agent：以菜单栏应用捕获屏幕（仅发送变化帧）与语音，流式送入规划模型，逐行生成点击/输入/滚动等命令并即时执行，附快速决策模型处理小判断。支持四种模式（Dry-run/Background/Drive/Guide）、安全门（发送/删除/支付/密码前确认、Esc 两次停止）、本地 JSONL 计时与 MCP server。需 macOS 14+、Command Line Tools 与 Python 3.11+，通过 make app 构建应用与 Python brain。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音请求即时驱动屏幕操作，边说边执行（planner 逐行输出命令）
- 支持任意模型：OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM 或任何 OpenAI 兼容服务器，适配器为轻量 HTTP 客户端
- 无模型即时命令（滚动/切换标签/点击等约 1 毫秒执行，不调用模型）
- 四种模式与安全门：Dry-run 预演、Esc 两次停止、触控鼠标键盘即暂停

## 适用场景

- 用语音让 Mac 自动完成界面操作（如查找联系人、搜索浏览器）
- Guide 模式下让 agent 只讲解标注、不动鼠标
- 通过 MCP 让 Claude Code 等其他 agent 观察屏幕并下发任务

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: Freefall is a voice and screen agent for macOS that works with any model: OpenAI, Anthropic, Google Gemini, OpenRou
> L49: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Stu


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `28149144c3b0` · [字段定义](../../DATASET.md)*
