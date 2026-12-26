# OnlyTerp/TerpPilot

⭐ 370 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OnlyTerp/TerpPilot) · 个人维护

**Windows 开源语音助手：语音控制本机应用与其他 agent**

面向 Windows 用户的语音助手：用户说出需求，它在后台读取窗口控件并点击真实按钮，可画图标注屏幕、执行例程与提醒、照看系统，并能把任务转交给 Claude Code、Codex 等编码 agent。短命令无需 AI 模型即可生效；危险操作（发送/删除/安装等）由代码判定并要求用户确认。运行后端可选 Anthropic/ChatGPT 订阅、API key，或本地显卡模型（约 24 GB 显存），本地路径数据不出机。含 Mac 原生 app，功能较少。作者自述项目处于早期阶段。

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

- 读取窗口控件名而非截图，可在后台窗口操作，本地模型即可驱动
- 发送/删除/安装等操作由代码强制要求用户确认
- 支持 Ollama、LM Studio、llama.cpp、vLLM 等本地模型后端，setup.toml 中各部件可替换
- 通过 MCP 或命令行让其他 agent 操控窗口

## 适用场景

- 语音指令直接在我的 Windows 应用里下单、填表、改设置
- 全本地运行，让语音与屏幕内容不出本机
- 让编码 agent 通过 MCP 帮我配置和操控 PC
- 用例程语音触发打开 OBS、Discord 等组合操作

## 场景标签

`语音 Agent` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: TerpPilot is an open source voice assistant for Windows that uses your PC with you. Say what you want: it answers, 
> L125:  Ears and voice hear you, a brain plans, code acts and then reads the window again, and risky steps wait for your 
> L130: - **Every part swaps.** One small file, `data/setup.toml`, says which brain, voice, ears and add-ons it uses. setu

## 星数曲线

```mermaid
xychart-beta
    title "OnlyTerp/TerpPilot 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 146 --> 390
    line [166, 299, 370]
```

2026-12-24 166 → 2026-12-26 370（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b49032360399` · [字段定义](../../DATASET.md)*
