# icodehq/icode-dive

⭐ 611 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护

**语音优先的桌面 computer-use 框架，向编码代理转交确认过的提示**

iCode Dive 是开源的语音优先 computer-use harness：按住说话后由 STT 转写，回合制规划模型观察活动窗口并调用工具，每个动作先过本地策略与审批（Confirm Pill、dry-run/自动/审查三种模式），再用 TTS 语音回复，并把确认过的提示与截图以结构化无头会话交给编码代理。运行时逻辑位于 Go sidecar（JSON-RPC 2.0），Electron 仅为薄壳；本地 JSONL 日志可回放，无遥测、无账号。语音路径默认 MiniMax 预设，DeepSeek 预设为实验性，另有 Qwen-Omni-Realtime/Gemini Live 可选实时路径。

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

- 回合制规划模型 + STT/TTS 语音前端的 computer-use 执行核
- 策略外置于模型：审批 Confirm Pill、动作/速率限制、循环守卫
- 本地 JSONL 审计日志与仅渲染端回放
- 一个 Orb 统一对接 12 个编码代理的结构化交接

## 适用场景

- 用语音控制桌面并逐步审批副作用操作
- 看到报错窗口后说一句，把带截图的提示交给编码代理修复
- 需要本地审计日志与回放的自动化操作记录

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L42: 2. **Connect a provider.** On first launch, Onboarding asks you to choose a voice mode and connect its model. **Age
> L99: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transie

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 411 --> 629
    line [429, 536, 561, 565, 570, 577, 602, 603, 608, 609, 611]
```

2026-12-17 429 → 2026-12-27 611（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `517afba76be5` · [字段定义](../../DATASET.md)*
