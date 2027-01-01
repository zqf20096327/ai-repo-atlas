# icodehq/icode-dive

⭐ 624 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**面向编码 agent 的语音优先本地桌面操作框架**

自称 OpenAI Skydive 的开源替代：语音优先的 computer-use harness，将用户语音转写后交由轮询规划模型决策，逐项操作经本地策略检查、语音确认后，把提示与截屏交给 Claude Code、Codex、Gemini CLI 等 12 个编码 agent 执行。提供 Windows/macOS/Linux 安装包，运行时核心为 Go sidecar（JSON-RPC 2.0），Electron 为外壳；支持 dry-run/审核/自动三种操作策略、本地 JSONL 审计日志与仅渲染回放。规划与语音模型依赖 MiniMax、DeepSeek、Qwen、Claude 等 API 密钥。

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

- 两种语音模式：Agent 轮询模式（默认 MiniMax 预设）与 Realtime 连续会话模式（Qwen-Omni-Realtime / Gemini Live）
- 仅捕获活动窗口，交互界面默认排除在模型截图之外
- 本地 JSONL 审计与仅渲染回放，无遥测、无监听端口
- 面向 12 个编码 agent 的统一语音交接（Orb + handoff card）

## 适用场景

- 语音口头下达桌面操作指令并逐项确认执行
- 对着报错窗口说一句话，把修复任务交接给 Claude Code 等 agent
- 需要本地审计日志与操作审批的桌面自动化流程

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8:  iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes you
> L101: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Orb, a transi
> L103: **Status: v0.5.20.** Settings → Model → Voice mode selects between two voice modes: the default **Agent** mode — p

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ebb8966d0b41` · [字段定义](../../DATASET.md)*
