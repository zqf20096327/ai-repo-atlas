# EschatiaLabs/localdive

⭐ 530 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**语音指挥电脑完成操作的本地 GUI 助手，全本地运行**

localdive 是一个全本地的语音桌面助手：用户说出指令后由四个可替换的本地部件协作——语音（VoxCPM/Kokoro/Piper/Moonshine）、Deixis 指针点击器、决策模型（单次前向读取 first-token logprobs 选动作）、可选语言模型。支持 Do 模式执行点击/输入/滚动/开应用，Show me 模式仅指示不点击。以 MCP 服务器形式向 Claude、Cursor、Codex、Hermes Agent 等客户端提供屏幕、输入与语音工具。依赖 Ollama 0.12.11+ 运行默认模型，Linux 需 X11 会话（Wayland 有限制），提供 --dry-run 与确认策略等安全机制。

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

- 决策循环单次前向读取 logprobs 选择动作，低于置信度阈值时询问用户
- 本地 MCP 服务器向 Claude/Cursor/Codex/Hermes Agent 等客户端提供屏幕、输入、语音工具
- 四部件架构（语音/Deixis/决策模型/语言模型）均可替换，支持任意 OpenAI 兼容端点
- 提供 --dry-run、风险动作确认、动作 JSONL 记录等安全机制

## 适用场景

- 用语音指令让电脑执行打开网页、改设置等操作
- 让助手指出界面控件位置并讲解操作步骤
- 把本地屏幕/输入/语音工具接入自己的 MCP 客户端
- 在无网络上传隐私顾虑的场景下用本地模型操控桌面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Talk to your computer. It does the task.
> L207: 1. **Voice, optional:** VoxCPM provides speech and voice cloning. The lighter sherpa-onnx path uses Kokoro or Pipe
> L214: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 62 --> 572
    line [104, 228, 387, 419, 440, 530]
```

2026-12-16 104 → 2026-12-21 530（+426）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6036ce5d441e` · [字段定义](../../DATASET.md)*
