# icodehq/icode-dive

⭐ 536 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音驱动的开源桌面操作编排器，可调起多款编码 Agent**

开源语音优先的 computer-use 框架：浮动 Dive Bar、Console 工作区、目标锚定 Overlay 与 Confirm Pill，由 Go sidecar 提供桌面桥接、策略与 JSON-RPC。单个 realtime 模型（Qwen-Omni-Realtime 或 Gemini Live）在同一会话内处理麦克风音频、屏幕帧与工具调用；有副作用操作经 dry-run/review/auto 策略与审批流程，历史以 JSONL 本地记录并可逐步回放。可在同一循环内调起 Claude Code、Codex、Gemini CLI 等编码 Agent。Electron 仅作 UI 壳，无账号与遥测。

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

- 单一 realtime 模型端到端处理语音、屏幕帧与工具调用
- dry-run/review/auto 三档策略与目标锚定的 Confirm Pill 审批
- 一次语音调用可在同一循环内路由到桌面操作或多款编码 Agent
- 本地 JSONL 历史记录与仅渲染层的会话回放

## 适用场景

- 用语音指挥桌面点击、输入等操作并逐步审批
- 在同一个语音循环里把编码任务派给 Claude Code/Codex 等 Agent
- 需要带审计日志与回放的可追溯自动化执行

## 场景标签

`GUI 自动化` `编码 Agent` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L73: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Dive Bar, an o
> L77: **Status: v0.3.2.** iCode Dive is a realtime-only computer-use harness: one realtime model (Qwen-Omni-Realtime or G

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 419 --> 546
    line [429, 536]
```

2026-12-17 429 → 2026-12-18 536（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8d81840893a7` · [字段定义](../../DATASET.md)*
