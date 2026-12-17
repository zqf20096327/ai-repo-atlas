# kendrekaran/freefall

⭐ 50 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kendrekaran/freefall) · 个人维护 · 中文 README

**macOS 菜单栏应用：语音或文字让 AI 实时操控你的 Mac**

开源 macOS 菜单栏应用，用户输入文字或语音指令后，AI 模型读取屏幕控件并执行点击、输入、滚动等操作，支持随时打断、接管鼠标暂停、不可逆操作前确认、以及屏幕标注指点模式。模型可选：通过本地 Claude Code CLI 使用 Claude 订阅、OpenCode 免费模型、DeepSeek/Kimi/MiniMax/OpenRouter/Anthropic/OpenAI/Gemini/Groq 的 API key、任意 Anthropic 或 OpenAI 兼容端点，或 Ollama/LM Studio 本地离线运行。无自有服务器与账号，密钥存于 macOS Keychain。需源码构建（Xcode），并授予辅助功能、屏幕录制等权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文字指令实时操控 Mac，支持边说边执行与随时接管
- 多模型接入：Claude Code CLI、OpenCode 免费模型、十余家 API 供应商与本地 Ollama/LM Studio
- 行式动作语言（click/type/drag/scroll 等）逐步执行并支持屏幕绘图标注
- 不可逆操作前强制确认，密钥保存在 macOS Keychain

## 适用场景

- 用语音让 Mac 帮我打开应用、回复消息、切换系统设置
- 不愿把屏幕数据交给云端时用本地模型私密地自动化操作
- 复杂任务中途改变主意，随时下达新指令纠正方向

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Freefall is an open-source macOS menu-bar app that lets an AI model operate your Mac in real time. You tell it what 
> L5: You choose the model. Freefall works with your Claude subscription through the local Claude Code CLI, with OpenCode'


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c65fa0226128` · [字段定义](../../DATASET.md)*
