# EschatiaLabs/localdive

⭐ 668 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**全本地语音驱动的桌面操作助手：听说、回答、点击完成任务**

localdive 是一个在 macOS/Windows/Linux 本机运行的语音桌面助手：语音输入后由本地决策模型逐动作用于点击、输入、滚动、打开应用，并提供只指点不点击的 Show me 模式。四个本地组件（语音、Deixis 指点器、决策模型、可选语言模型）均可替换或子集使用，决策基于首 token 概率与置信阈值，低于阈值会询问用户。默认模型经 Ollama 0.12.11+ 运行，同时作为本地 MCP 服务器向 Claude、Cursor、Codex、Hermes Agent 等客户端暴露屏幕、输入和语音工具。Linux 需 X11 会话；安全机制含风险确认、dry-run 与双重 Escape 停止。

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

- Do 模式执行点击/输入/拖拽/按键，Show me 模式仅指点并解释步骤
- 本地决策模型单次前向传播选动作，按 act_min_confidence 决定执行或询问用户
- 内置 MCP 服务器，向 MCP 客户端提供本地屏幕、输入与语音工具
- tiny/balanced/max/hermes 四档模型配置，含 8GB/16GB/24GB 硬件指引

## 适用场景

- 语音口令让电脑代为打开应用、填写表单等桌面操作
- 不熟悉界面时让助手指出下一步该点的控件
- 给 Claude/Cursor 等客户端接入本地屏幕与输入能力
- 在离线或隐私要求环境下完成 GUI 自动化

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Talk to your computer. It does the task.
> L243: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3e7a4cbc1604` · [字段定义](../../DATASET.md)*
