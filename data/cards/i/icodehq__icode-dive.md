# icodehq/icode-dive

⭐ 561 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护 · 中文 README

**语音优先的桌面操作编排工具：用语音驱动桌面动作与编码 Agent**

开源的语音优先 computer-use harness，由浮动 Dive Bar、Console 工作区、目标 Overlay 和 Confirm Pill 组成，运行时逻辑位于 Go sidecar（JSON-RPC 2.0 over NDJSON），Electron 仅作 UI 壳。单个 realtime 模型（Qwen-Omni-Realtime 或 Gemini Live）在同一会话处理麦克风音频、屏幕帧与工具调用；默认只捕获活动窗口，副作用操作经 dry-run/review/auto 策略与批准流程，历史以 JSONL 本地记录并可回放；无账号与遥测，API key 经 OS 安全存储加密。v0.3.13 已移除 whisper.cpp 与文本规划模型路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 realtime 模型端到端处理语音、屏幕帧与工具调用
- 副作用操作支持 dry-run/review/auto 策略与目标锚定批准（Confirm Pill）
- 本地 JSONL 运行历史、步骤化回放且回放不执行任何操作
- 同一语音循环可调用 Claude Code、Codex、Gemini CLI 等编码 Agent

## 适用场景

- 用语音指令让工具代替我点击、输入完成桌面任务
- 在编码 Agent 执行任务时用语音下达并审批操作
- 需要本地记录并逐步回放审查自动化操作过程

## 场景标签

`语音 Agent` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L73: **Say it. Dive does it.** iCode Dive is an open-source, voice-first computer-use harness: a floating Dive Bar, an o
> L77: **Status: v0.3.13.** iCode Dive is a realtime-only computer-use harness: one realtime model (Qwen-Omni-Realtime or 

## 星数曲线

```mermaid
xychart-beta
    title "icodehq/icode-dive 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 416 --> 574
    line [429, 536, 561]
```

2026-12-17 429 → 2026-12-19 561（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f0443dcc6f91` · [字段定义](../../DATASET.md)*
