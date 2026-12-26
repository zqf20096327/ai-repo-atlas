# icodehq/icode-dive

⭐ 609 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**给桌面操作与编码 Agent 的语音优先控制台：说话即执行**

开源的语音优先 computer-use harness（Electron 外壳 + Go sidecar）：按住快捷键说话后经 STT 转写，由回合制规划模型驱动观察活动窗口、调用工具、按策略检查每个动作的循环，结果经 TTS 播报，并以本地 JSONL 日志与仅渲染器回放记录全过程。默认接入 MiniMax M4 规划器与 MiniMax STT/TTS，可选 Qwen-Omni-Realtime 或 Gemini Live 实时路径；还可把语音确认后的提示词连同截屏交给 12 种编码 Agent 的无头会话。面向需要在桌面与终端 Agent 间加入语音、审批与审计流程的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 回合制 agent loop：STT → 规划器 → 策略门控工具调用 → TTS
- 目标锚定的 Confirm Pill 审批、dry-run/review/auto 策略与循环防护
- 本地 JSONL 审计日志与仅渲染器回放，无遥测、无监听端口
- Orb 把口头指令落地为带截图的提示词并移交 12 种编码 Agent

## 适用场景

- 用语音直接操作桌面并逐条审批副作用动作
- 对着报错窗口说 fix this error，确认后交给 Claude Code 处理
- 需要可审计回放的桌面自动化操作记录

## 场景标签

`语音 Agent` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L71: - **One voice for coding agents.** The same policy, approvals, journal and replay cover desktop actions and handoff
> L84: **Status: v0.5.13.** Settings → Model → Voice mode selects between the default **Agent** path — push-to-talk STT (M

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 411 --> 627
    line [429, 536, 561, 565, 570, 577, 602, 603, 608, 609]
```

2026-12-17 429 → 2026-12-26 609（+180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7e3c0f328f7a` · [字段定义](../../DATASET.md)*
