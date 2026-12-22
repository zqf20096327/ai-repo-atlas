# icodehq/icode-dive

⭐ 577 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**开源语音优先桌面操作 harness：语音驱动桌面动作与编码 agent**

iCode Dive 是开源的语音优先 computer-use harness：浮动的 Dive Bar、Console 工作区、目标 Overlay 与 Confirm Pill 组成界面，由 Go sidecar 承载桌面桥、策略引擎、审批、本地日志与 JSON-RPC，Electron 仅作 UI 壳。单一 realtime 模型（Qwen-Omni-Realtime 或 Gemini Live）在同一会话处理麦克风音频、语音回复、可选活动窗口帧与策略门控工具调用；旧的 whisper.cpp 与文本规划路径已移除。同一语音循环可路由到 Claude Code、Codex、Gemini CLI 等 12 个编码 agent。副作用操作经 dry-run/review/auto 策略与目标锚定审批，历史以 JSONL 本地存储，无遥测。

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

- 单一 realtime 会话承载音频、屏幕帧与工具调用（Qwen-Omni-Realtime / Gemini Live 适配器）
- 副作用操作支持 dry-run/review/auto 策略与 Confirm Pill 目标锚定审批
- 同一循环内语音调用 Claude Code、Codex、Gemini CLI 等 12 个编码 agent
- 核心逻辑在 JSON-RPC 2.0 sidecar 后，Electron 为纯 UI 壳

## 适用场景

- 用语音指令让模型观察活动窗口并执行点击、输入等桌面操作
- 以语音统一调度 Claude Code、Codex 等编码 agent
- 需要审批门控与本地审计记录的自动化桌面任务

## 场景标签

`GUI 自动化` `语音 Agent` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L73: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Dive Bar, an o
> L77: **Status: v0.5.4.** iCode Dive is a realtime-only computer-use harness: one realtime model (Qwen-Omni-Realtime or G
> L115: - **One realtime model, end to end.** Qwen-Omni-Realtime and Gemini Live adapters stream microphone audio, optiona

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 415 --> 591
    line [429, 536, 561, 565, 570, 577]
```

2026-12-17 429 → 2026-12-22 577（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `05ebff2a3552` · [字段定义](../../DATASET.md)*
