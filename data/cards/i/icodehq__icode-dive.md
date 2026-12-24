# icodehq/icode-dive

⭐ 603 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面 computer-use 编排器，语音指挥编码 agent**

自称 OpenAI Skydive 的开源替代：一个悬浮 Orb 界面，通过实时多模态模型（Qwen-Omni-Realtime 或 Gemini Live）接收麦克风语音与活动窗口画面，由 Go sidecar 执行桌面操作，所有动作经 dry-run/review/auto 策略、Confirm Pill 审批与本地 JSONL 审计日志；还能把口语转成带截图的 grounded prompt，以 headless 会话交给 Claude Code、Codex、Gemini CLI 等 12 个编码 agent。提供 Windows/macOS/Linux 安装包，也可源码构建；README 未含许可证之外的依赖说明，遥测为零。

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

- 仅捕获活动窗口，交互界面默认从模型截图中排除
- 策略外置于模型：dry-run/review/auto、频率与动作限制、循环防护
- 本地 JSONL 审计日志与仅渲染层的回放，回放不执行动作
- 单一实时会话承载语音、画面帧与工具调用，含离线 mock provider

## 适用场景

- 用语音操作桌面并逐步审批高风险动作
- 对报错窗口说「修复这个错误」并交给 Claude Code 等编码 agent
- 需要本地审计日志与可回放运行记录的桌面自动化

## 场景标签

`GUI 自动化` `语音 Agent` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that sees the active
> L81: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transie
> L106: - **One realtime model, end to end.** Qwen-Omni-Realtime and Gemini Live adapters stream microphone audio, optiona

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 412 --> 620
    line [429, 536, 561, 565, 570, 577, 602, 603]
```

2026-12-17 429 → 2026-12-24 603（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a63cc71322ee` · [字段定义](../../DATASET.md)*
