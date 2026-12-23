# icodehq/icode-dive

⭐ 602 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的开源电脑操作编排器，统一调度桌面动作与编码 agent**

开源的语音优先 computer-use harness（Electron 壳 + Go sidecar）：单一 realtime 模型（Qwen-Omni-Realtime 或 Gemini Live）接收麦克风音频与活动窗口帧，通过工具调用执行点击/输入等桌面动作，或调用 Claude Code、Codex、Gemini CLI 等编码 agent。带策略引擎、dry-run/审阅/自动三级副作用控制、目标旁 Confirm Pill 审批、本地 JSONL 历史与回放，无账号与遥测。支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 realtime 会话端到端处理语音、屏幕帧与工具调用
- dry-run/审阅/自动策略与目标锚定 Confirm Pill 审批
- 同一循环内以语音调用 12 种编码 agent
- 本地 JSONL 历史记录与渲染器内回放（不执行动作）

## 适用场景

- 用语音驱动桌面点击、输入等操作
- 语音向 Claude Code/Codex 等 agent 下达编码任务
- 需要对电脑自动化动作做审批与审计的场景

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L73: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Dive Bar, an o
> L115: - **One realtime model, end to end.** Qwen-Omni-Realtime and Gemini Live adapters stream microphone audio, optiona
> L121: - **Agent voice.** One voice, one task, one result: Dive calls Claude Code, Codex, Gemini CLI, Cursor, GitHub Copi

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 412 --> 619
    line [429, 536, 561, 565, 570, 577, 602]
```

2026-12-17 429 → 2026-12-23 602（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6297526916f2` · [字段定义](../../DATASET.md)*
