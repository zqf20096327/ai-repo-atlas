# icodehq/icode-dive

⭐ 603 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面 computer-use 编排器，向编码 agent 递交带视觉的任务**

一款语音优先的 computer-use 工具：悬浮 Orb 接收语音目标，实时多模态模型（Qwen-Omni-Realtime 或 Gemini Live）读取活动窗口并规划动作，动作经 dry-run/review/auto 策略与确认药丸审批后由本地 Go sidecar 执行；桌面日志以 JSONL 与帧形式本地记录，回放仅渲染不执行。当工作属于代码时，将口语转为经屏幕语境锚定的 prompt，连同截图递交 Claude Code、Codex 等 12 个编码 agent 的 headless 会话。提供 Windows/macOS/Linux 安装包，无账号、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅捕获活动窗口，交互界面默认从模型截图中排除
- 策略与审批在模型之外：动作/速率限制与循环防护
- 本地 JSONL 审计日志与仅渲染的回放
- Go sidecar 经 JSON-RPC 2.0 承载运行时，Electron 仅作 UI 壳

## 适用场景

- 用语音操控桌面并逐步审批副作用动作
- 对着报错窗口说一句话，把带截图的 prompt 交给编码 agent 修复
- 需要本地审计与回放的自动化操作记录

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that sees the active
> L48: - **One voice for coding agents.** The same policy, approvals, journal and replay cover desktop actions and handoff
> L59: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transie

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e6a1cebeba1` · [字段定义](../../DATASET.md)*
