# EschatiaLabs/localdive

⭐ 732 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**本地语音桌面操作助手：说话让电脑执行任务**

以本地模型驱动的语音桌面自动化工具：常驻后台监听语音，用户说或输入任务后，决策模型在单次前向中从候选动作中选一并通过置信度阈值决定执行或询问用户，可点击、输入、滚动、打开应用；另有 Show me 模式仅指示控件不点击。四部分（语音、Deixis 点击定位、决策模型、可选语言模型）均可替换子集使用；同时提供本地 MCP 服务器，向 Claude、Cursor 等 MCP 客户端暴露屏幕、输入与语音工具。默认依赖 Ollama 运行模型，支持 npm/Homebrew/Scoop/源码安装，覆盖 macOS/Windows/Linux（Linux 需 X11）。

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

- 决策模型单次前向读取首 token 概率选动作，低于置信度阈值则询问用户
- Do 模式执行点击/输入/滚动/拖拽/开应用，Show me 模式仅指示不点击
- 本地 MCP 服务器向 Claude、Cursor、Codex、Hermes Agent 等客户端提供屏幕/输入/语音工具
- 多档模型配置（tiny/balanced/max/hermes 及 LM Studio、mlx-vlm 专用档）

## 适用场景

- 语音对电脑下达任务，让它代为点击、输入、打开应用
- 让助手指出界面上某个控件的位置并解释下一步
- 把自己的屏幕、输入与语音能力通过 MCP 接入已有 AI agent
- 希望桌面操作数据留在本机、不发送云端

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Talk to your computer. It does the task.
> L243: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh
> L295: localdive is a local MCP server with screen, input and voice tools. Claude, Cursor, Codex, Hermes Agent and other 

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 42 --> 794
    line [104, 228, 387, 419, 440, 530, 563, 591, 620, 651, 668, 682, 693, 718, 726, 732]
```

2026-12-16 104 → 2027-01-01 732（+628）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `075ba0d3c88e` · [字段定义](../../DATASET.md)*
