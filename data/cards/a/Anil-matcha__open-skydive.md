# Anil-matcha/open-skydive

⭐ 4,777 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Anil-matcha/open-skydive) · 个人维护

**语音+屏幕驱动的桌面操作 agent，用语音让电脑执行任务**

开源 voice-and-screen agent，覆盖 macOS/Windows/Linux：截取屏幕画面与用户语音或文本指令，由 planner 模型逐行生成鼠标键盘命令，经安全门校验后在本机执行，形成感知-行动循环。支持 API key 接入 OpenAI/Anthropic/Google/OpenRouter/DeepSeek 或本地模型，也可复用已有 ChatGPT/Claude 订阅的 Codex 与 Claude Code CLI。提供 dry-run/background/drive/guide 四种模式、本地语音转写模型（parakeet/whisper 等）、MCP server 接口与多层安全机制（Esc 双击中止、危险操作确认、密码字段不读取、无遥测）。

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

- 屏幕截图流+planner 模型逐行生成命令的安全门执行循环
- 支持 API key、本地模型及 ChatGPT/Claude 订阅复用（Codex/Claude Code CLI）
- 本地语音转写模型（parakeet/canary/whisper）下载与 SHA-256 校验
- 提供 MCP server 与 dry-run/background/drive/guide 四种模式

## 适用场景

- 用语音让 Mac 自动完成打开应用、搜索、滚动等桌面操作
- 不想把屏幕内容发到云端时用本地模型与本地语音转写
- 把 openskydive 的动作控件通过 MCP 集成到其他 agent 流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Open Skydive is an open-source voice-and-screen agent. It watches your screen, listens to you (or reads what you typ
> L118: 1. A change-gated, downscaled stream of screenshots and your request go to the planner model.
> L123: Commands: `move`, `click`, `double`, `drag`, `scroll`, `type`, `press`, `wait`, `open`, `say`, `done`, plus elemen

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/open-skydive 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3822 --> 4863
    line [3908, 4101, 4229, 4439, 4601, 4691, 4777]
```

2026-12-18 3,908 → 2026-12-24 4,777（+869）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98c50fd382b8` · [字段定义](../../DATASET.md)*
