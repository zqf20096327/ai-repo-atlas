# EschatiaLabs/localdive

⭐ 591 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**本地模型的语音桌面操作助手：听指令并代你点击执行**

localdive 在 macOS/Windows/Linux 本机运行，用户通过语音或文字下达任务，由本地决策模型读取屏幕与无障碍树、选择动作，控制鼠标键盘完成点击、输入、滚动、打开应用等操作，含只指引不点击的 Show me 模式。默认模型经 Ollama 运行，四个组件（语音、指针、决策模型、语言模型）均可替换或单独使用。以 MCP server 形式向 Claude、Cursor、Codex 等 MCP 客户端暴露屏幕、输入与语音工具。需要 Ollama 0.12.11+ 与 uv/pipx，Linux 需 X11 会话。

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

- 单次前向传播决策循环，低于置信阈值时向用户确认
- 语音链路：sherpa-onnx + Moonshine 听写，Kokoro/Piper 朗读，VoxCPM 可选语音克隆
- 作为本地 MCP server 向 Claude/Cursor/Codex/Hermes Agent 提供 screen/input/voice 工具
- tiny/balanced/max/hermes 四档模型配置，对应 8/16/24/32 GB 机器

## 适用场景

- 说话让助手在本机完成打开网页、改设置等桌面操作
- 让 AI 指出界面中某个控件的位置并解释下一步
- 把本地屏幕与语音工具接入自己的 MCP 客户端
- 完全离线环境下驱动 GUI 自动化

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L199: - **Do mode** carries out a task. It can click, type, scroll, drag, open apps and press keys.
> L239: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh
> L281: localdive is a local MCP server with screen, input and voice tools. Claude, Cursor, Codex, Hermes Agent and other 

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 56 --> 639
    line [104, 228, 387, 419, 440, 530, 563, 591]
```

2026-12-16 104 → 2026-12-23 591（+487）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0c293ef83daa` · [字段定义](../../DATASET.md)*
