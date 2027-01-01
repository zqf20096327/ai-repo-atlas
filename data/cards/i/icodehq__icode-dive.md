# icodehq/icode-dive

⭐ 624 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面 computer-use 工具，向编码 agent 交接任务**

开源的 OpenAI Skydive 替代品：语音优先的 computer-use harness。用户说出目标后，它转录语音、运行轮转式规划循环、观察活动窗口并调用工具，每个动作经策略检查与语音/悬浮确认后执行，通过 TTS 播报结果。支持向 Claude Code、Codex、Gemini CLI 等 12 个编码 agent 交接结构化会话。运行时逻辑在 Go sidecar 中，Electron 为薄壳，无遥测。安装方式为下载平台安装包或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音输入→规划→策略检查→语音确认→TTS 播报的桌面操作循环
- 动作审批与本地 JSONL 审计日志，回放不执行动作
- 两套语音模式：Agent（轮转式规划）与 Realtime（连续会话）
- Go sidecar 承载运行逻辑，Electron 为一次性外壳

## 适用场景

- 用语音控制桌面并让编码 agent 修复屏幕上的错误
- 需要对桌面自动化动作做审批与审计的场景
- 向多个编码 agent 统一交接带截图上下文的任务

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L101: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transi

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 15 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 410 --> 643
    line [429, 536, 561, 565, 570, 577, 602, 603, 608, 609, 611, 615, 622, 624, 624]
```

2026-12-17 429 → 2027-01-01 624（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9e654a85f1f0` · [字段定义](../../DATASET.md)*
