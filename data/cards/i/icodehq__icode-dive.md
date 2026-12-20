# icodehq/icode-dive

⭐ 565 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的本地桌面操作 harness，语音驱动桌面动作与编码 agent**

开源、语音优先、local-first 的 computer-use harness：单个 realtime 模型（Qwen-Omni-Realtime 或 Gemini Live）在一个会话内处理麦克风音频、语音回复、可选活动窗口帧与工具调用；Go sidecar 承载桌面桥、策略引擎、审批、Confirm Pill、Overlay、本地历史与 JSON-RPC，Electron 仅为 UI 壳。语音可将任务路由到桌面点击/输入，或调用 Claude Code、Codex、Gemini CLI 等编码 agent。带 dry-run/review/auto 策略、确认气泡、JSONL 本地运行日志与历史回放；已移除 whisper.cpp 与文本规划模型路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 realtime 模型端到端处理音频、屏幕帧与工具调用
- 编码 agent 语音路由：Claude Code/Codex/Gemini CLI 等在同一 loop 内被调用
- 副作用动作支持 dry-run/审批/自动三种策略与循环防护
- JSON-RPC sidecar 架构，无账户、无遥测、API key 经 OS 安全存储加密

## 适用场景

- 用语音指挥桌面操作并逐步审批副作用动作
- 一个语音入口同时驱动编码 CLI agent 与桌面动作
- 录制并回放语音任务执行历史做审计

## 场景标签

`GUI 自动化` `编码 Agent` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L73: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Dive Bar, an o
> L77: **Status: v0.3.18.** iCode Dive is a realtime-only computer-use harness: one realtime model (Qwen-Omni-Realtime or 

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 416 --> 578
    line [429, 536, 561, 565]
```

2026-12-17 429 → 2026-12-20 565（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d840ac868a10` · [字段定义](../../DATASET.md)*
