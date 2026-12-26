# EschatiaLabs/localdive

⭐ 668 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**全本地语音桌面自动化助手：说话即操作电脑**

localdive 是一个在 macOS/Windows/Linux 本地运行的语音桌面助手：启动后常驻托盘持续监听，用户说话或输入指令，由本地决策模型逐步选择点击、输入、滚动、打开应用等操作执行任务；含 Do 模式执行与 Show me 模式仅指示不点击两种形态。架构分语音、点击器（Deixis）、决策模型、语言模型四部分，各部分可替换或裁剪。默认模型经 Ollama 运行，决策依赖首 token logprobs。同时作为本地 MCP 服务器，向 Claude、Cursor、Codex 等客户端提供屏幕、输入与语音工具。安装支持 npm/npx、Homebrew、Scoop、uv、pipx 与源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地决策模型按首 token 概率选择动作，低于置信度阈值转为询问用户
- Do 模式执行任务，Show me 模式仅圈点指示不自动点击
- 内置 MCP 服务器，为 Claude/Cursor/Codex/Hermes 等客户端提供本地屏幕、输入、语音工具
- 安全机制：屏幕文本不可授权新任务、风险动作需确认、--dry-run 预演、JSONL 记录动作

## 适用场景

- 不动手用语音让电脑完成打开网页、改主题等操作
- 视力或操作不便时让助手指出界面控件位置
- 给本地 agent 接入屏幕查看与鼠标键盘控制能力
- 离线环境下用自有硬件运行桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Talk to your computer. It does the task.
> L236: 1. **Voice, optional:** sherpa-onnx listens with Moonshine and speaks with Kokoro or Piper by default. VoxCPM is a
> L285: localdive is a local MCP server with screen, input and voice tools. Claude, Cursor, Codex, Hermes Agent and other 

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 48 --> 724
    line [104, 228, 387, 419, 440, 530, 563, 591, 620, 651, 668]
```

2026-12-16 104 → 2026-12-26 668（+564）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a1c55c5ccfa0` · [字段定义](../../DATASET.md)*
