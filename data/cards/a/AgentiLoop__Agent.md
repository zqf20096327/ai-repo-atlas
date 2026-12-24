# AgentiLoop/Agent

⭐ 663 · Swift · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/AgentiLoop/Agent) · [官网](https://agentiloop.ai) · 组织维护

**macOS 原生 AI 代理：自动操作应用、写码与执行任务**

Swift/SwiftUI 编写的 macOS 原生应用，将 27 个 LLM 提供方与端上 Apple Intelligence 接入自主任务循环：读取代码库、修复并构建 Xcode 工程、通过 Accessibility API 驱动任意 Mac 应用、以用户或 root 身份运行 shell、运行 AppleScript/JXA、经 iMessage 回报结果、语音唤醒。提供 AgentScript 运行时编译 Swift 脚本、/auto 目标循环、自验证与回滚机制、MCP 服务器接入与最多 3 个并发子代理。面向 Mac 用户；需自带 API key，本地运行受内存限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 27 个 LLM 提供方（云端与本地 Ollama/vLLM/LM Studio）及端上 Apple Intelligence
- 通过 Accessibility API 动态自动化任意 Mac 应用，内置 AppleScript/JXA 与 51 个 ScriptingBridge 桥
- 自验证任务循环：goal_state 需证据标记，可一键回滚或整任务 rewind
- 支持 MCP 服务器与最多 3 个并发隔离子代理

## 适用场景

- 用自然语言让代理修复 bug、构建 Xcode 工程并提交 diff
- 自动化日常 Mac 应用操作（音乐播放、发 iMessage、日历查询）
- 使用本地 Ollama/vLLM 离线运行任务
- 通过 iPhone 短信远程控制 Mac 执行任务

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L24: **One app. Any AI. Total command over your Mac.**
> L26: Agent! is a 100% native Swift 6.4 / SwiftUI app that wires **27 LLM providers** — Claude, Codex, OpenAI, Gemini, Gr

## 星数曲线

```mermaid
xychart-beta
    title "AgentiLoop/Agent 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 656 --> 665
    line [657, 658, 659, 660, 659, 660, 662, 664, 663, 664, 663, 663]
```

2026-11-25 657 → 2026-12-24 663（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d2bcc479b445` · [字段定义](../../DATASET.md)*
