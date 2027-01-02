# icodehq/icode-dive

⭐ 626 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面 computer-use 编排工具，向编程代理传递确认后的指令**

iCode Dive 是开源的语音优先 computer-use harness：语音转写后由规划模型驱动回合制代理循环，观察活动窗口、调用工具、按本地策略校验每个动作、经 TTS 播报结果，并把确认后的提示词与截图交给 Claude Code、Codex、Gemini CLI 等 12 个编程代理。提供 Windows/macOS/Linux 安装包，Apache-2.0，无遥测；当前版本 v0.5.20，部分预设（DeepSeek/Qwen/Claude）为实验性、未通过其任务套件基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语音模式：Agent（回合制 push-to-talk）与 Realtime（Qwen-Omni-Realtime/Gemini Live 连续会话）
- 目标锚定 Confirm Pill 语音/点击审批，副作用动作支持 dry-run/review/auto 策略
- 本地 JSONL 审计日志与 renderer-only 回放，动作不重复执行
- Go sidecar 承载运行时逻辑，Electron 仅作薄壳，无账户无遥测

## 适用场景

- 用语音驱动桌面操作并逐步审批副作用动作
- 对着报错窗口说"修复这个错误"，把确认后的提示词交给编程代理
- 审计与回放每次代理运行的操作步骤与截图

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L42: 2. **Connect a provider.** On first launch, Onboarding asks you to choose one of the two voice modes and connect it
> L78: |Harness|Go sidecar|Active-window capture, accessibility targeting, verification, approvals, local journal|

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 15 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 410 --> 643
    line [429, 536, 561, 565, 570, 577, 602, 603, 608, 609, 611, 615, 622, 624, 624]
```

2026-12-17 429 → 2027-01-02 624（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7fe876a86b00` · [字段定义](../../DATASET.md)*
