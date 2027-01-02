# EschatiaLabs/localdive

⭐ 737 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/EschatiaLabs/localdive) · [官网](https://localdive.info) · 组织维护

**本地语音桌面助手：说话即可让本地模型操作电脑**

在本地运行的全平台语音/桌面自动化助手：常驻托盘持续监听语音，读取屏幕与无障碍树，由本地决策模型按置信度选择点击、输入、滚动等动作，低置信度时转人工询问；支持 Do（执行任务）、Show me（仅指示不点击）与纯语音回复模式，并可作 MCP 服务器向 Claude、Cursor 等客户端提供本地屏幕、输入与语音工具。默认模型经 Ollama 运行，决策依赖 first-token logprobs；Linux 需 X11 会话，Wayland 有输入与截屏限制。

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

- 语音常驻监听、可随时打断与口头纠正任务
- 决策模型一次前向推理选动作并读取置信度，低于阈值转询问
- Do / Show me / answer 四模式路由与安全策略
- 内置 MCP 服务器供外部 agent 调用本地工具

## 适用场景

- 用语音让电脑自动完成点击、打字等桌面操作
- 让 AI 指出界面上某控件位置并讲解步骤而不代点
- 给本地 coding agent 提供屏幕、输入与语音的 MCP 工具
- 离线/隐私场景下用自有硬件运行桌面助手

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Talk to your computer. It does the task.
> L243: For each action, localdive captures the screen and reads the OS accessibility tree. The decision model scores a sh
> L295: localdive is a local MCP server with screen, input and voice tools. Claude, Cursor, Codex, Hermes Agent and other 

## 星数曲线

```mermaid
xychart-beta
    title "EschatiaLabs/localdive 星数(近 17 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 42 --> 794
    line [104, 228, 387, 419, 440, 530, 563, 591, 620, 651, 668, 682, 693, 718, 726, 732, 732]
```

2026-12-16 104 → 2027-01-02 732（+628）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0b923bdc6ef2` · [字段定义](../../DATASET.md)*
