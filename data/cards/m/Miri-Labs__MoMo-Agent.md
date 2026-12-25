# Miri-Labs/MoMo-Agent

⭐ 57 · Swift · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Miri-Labs/MoMo-Agent) · [官网](https://momoagent.im) · 组织维护 · 中文 README

**运行在 Mac 上的自托管个人 agent，录音转写并跟进承诺**

开源个人 agent，运行于 Apple silicon Mac，通过 Apple Watch 或蓝牙耳机录制对话，在本地用 Core ML 做语音转写与说话人区分，将决定与承诺记入 Markdown 形式的记忆库，支持在聊天中回询并附音频出处。可接入 Codex、Claude 或兼容 API 的模型执行任务（如起草 PR，推送需用户批准）。需 macOS 15+、iOS 18+、watchOS 10+；提供 .dmg 下载与 TestFlight 手机端，源码构建需 Xcode、uv、Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core ML 本地转写与说话人区分，无按分钟计费
- 记忆库以 Markdown 笔记组织，引用可回溯原始音频
- 支持 Tailscale 或加密中继在设备间同步录音
- 附 MoMo Personal Agent Benchmark，可贡献合成用例

## 适用场景

- 录下讨论后回询当时的决定与待办事项
- 把会议结论转化为 GitHub PR 草稿供审阅
- 在本地保留转录与记忆、数据不出本机的场景

## 场景标签

`语音识别` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: MoMo is an open-source personal agent that runs on your Mac. Record a conversation with your Apple Watch or Bluetoot
> L48: |Local transcription|Your Mac uses Core ML to transcribe audio and distinguish speakers. There is no per-minute fee
> L49: |Chat, briefings, and memory|Your Mac runs the agent. If you use a cloud model, its provider receives relevant cont

## 星数曲线

```mermaid
xychart-beta
    title "Miri-Labs/MoMo-Agent 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 60
    line [27, 28, 29, 31, 32, 37, 39, 41, 42, 43, 48, 49, 51, 52, 53, 54, 57, 57]
```

2026-11-26 27 → 2026-12-25 57（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `619dc32edcc0` · [字段定义](../../DATASET.md)*
