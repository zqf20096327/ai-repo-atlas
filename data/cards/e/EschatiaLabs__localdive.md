# EschatiaLabs/localdive

⭐ 693 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**本地语音电脑助手：听你说话并代为操作屏幕**

localdive 是一个完全本地运行的语音驱动桌面助手：常驻后台监听语音，读取屏幕与系统无障碍树，由本地决策模型在单次前向传播中选择动作，执行点击、输入、滚动、拖拽、打开应用等操作，也提供只指示不点击的 Show me 模式。语音部分用 sherpa-onnx 配 Moonshine/Kokoro/Piper，模型经 Ollama、LM Studio 或 mlx-vlm 运行。同时作为本地 MCP 服务器，向 Claude、Cursor、Codex、Hermes Agent 等客户端提供屏幕、输入与语音工具。支持 macOS/Windows/Linux，Linux 仅支持 X11 会话。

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

- 本地决策模型按 first-token logprobs 选择动作，低于置信度阈值时转而询问用户
- 语音链路：sherpa-onnx 监听（Moonshine）与合成（Kokoro/Piper），VoxCPM 可选支持语音克隆
- 提供 Do / Show me / answer / ask 四种请求路由，Show me 模式只指示不点击
- 内置 MCP 服务器，向外部 agent 暴露本地屏幕、输入与语音工具

## 适用场景

- 用语音指令让电脑代为完成打开网页、切换主题等桌面操作
- 让助手指出界面上的目标控件并讲解操作步骤
- 把自己的屏幕、输入和语音能力通过 MCP 提供给 Claude、Cursor 等 agent 使用
- 在无法或不愿使用云服务的环境下本地运行语音桌面助手

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L243: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh
> L206: - **MCP** gives other agents local screen, input and voice tools.

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 46 --> 751
    line [104, 228, 387, 419, 440, 530, 563, 591, 620, 651, 668, 682, 693, 693]
```

2026-12-16 104 → 2026-12-29 693（+589）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9d8fd2e8cfe2` · [字段定义](../../DATASET.md)*
