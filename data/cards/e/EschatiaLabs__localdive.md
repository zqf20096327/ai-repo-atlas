# EschatiaLabs/localdive

⭐ 387 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.mertkayacs.com) · 组织维护

**全本地语音操控电脑的开源助手，可完全离线运行**

localdive 是一款运行在用户本机的语音+GUI 自动化助手，覆盖 macOS/Windows/Linux。由四个可替换的本地部件组成：语音（VoxCPM 或 sherpa-onnx/Kokoro/Piper/Moonshine）、屏幕点击定位模型 Deixis、决策模型（单次前向传播读取首 token logprobs 选动作）、可选语言模型。提供 Do 与 Show me 两种模式、置信度低于阈值时回询用户、风险操作确认、--dry-run 与 JSONL 动作记录等安全机制，并以 MCP server 形式向其他 agent 暴露屏幕/输入/语音工具。Apache-2.0 许可，无遥测。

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

- 决策模型以单次前向传播+首 token logprobs 选择动作，低于置信度阈值时询问用户
- 四个本地部件均可替换，可只用 Deixis+决策模型从 CLI/MCP 调用
- MCP server 向 Claude Desktop/Cursor/Codex 等 agent 暴露屏幕、输入与语音工具
- 支持 OpenAI 兼容端点接入自定义模型，无遥测、无账户

## 适用场景

- 语音指令让电脑执行打开网页、点按、输入等桌面操作
- 让 AI 指出并解释界面上某控件的位置（Show me 模式）
- 把本机屏幕与输入能力作为 MCP 工具接入自己的 agent
- 离线环境下使用语音助手而数据不出本机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Talk to your computer. It listens, answers and does the task, with local models on your own machine.
> L229: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh
> L240: |Price|Free, Apache-2.0|Pro plans at $100 or $500 per month; Business Premium users are also eligible|

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 76 --> 415
    line [104, 228, 387]
```

2026-12-16 104 → 2026-12-18 387（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fcef9920c6a7` · [字段定义](../../DATASET.md)*
