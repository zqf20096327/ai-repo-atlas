# EschatiaLabs/localdive

⭐ 419 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.mertkayacs.com) · 组织维护

**给终端用户的本地语音桌面助手：听指令并操作电脑**

本地方案：语音或文字下达任务后，通过决策模型每步在候选动作中打分（读取首 token logprobs），配合屏幕截取、无障碍树与视觉定位模型完成点击、输入、滚动、打开应用等操作；支持 Do 模式执行与 Show me 模式仅指路，语音环节由 VoxCPM/sherpa-onnx 等本地组件承担，语言模型可选。默认经 Ollama 运行模型，作为 MCP server 可被 Claude、Cursor、Codex 等 MCP 客户端调用。Apache-2.0，支持 macOS/Windows/Linux，Linux 限 X11。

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

- 决策模型单次前向打分选动作，低于置信度阈值时询问用户
- 本地运行：截图、音频与提示留在本机，无遥测无账号
- 内置 MCP server，向其他 agent 开放屏幕、输入与语音工具
- 安全机制：风险动作需确认、--dry-run 预演、JSONL 动作记录

## 适用场景

- 不联网或不想订阅云服务，用本地模型语音操控电脑
- 让助手帮我打开应用、点击界面完成任务
- 把屏幕与输入操作作为 MCP 工具挂给我的 agent
- 只要指路不动手：让它在界面上圈出下一步操作的位置

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Talk to your computer and it does the task. localdive listens, answers, points and clicks with models that run on y
> L167: - **Decision loop** picks each action with one forward pass and a probability. The optional brain writes replies, 
> L206: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 73 --> 450
    line [104, 228, 387, 419]
```

2026-12-16 104 → 2026-12-19 419（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0d0a4291a103` · [字段定义](../../DATASET.md)*
