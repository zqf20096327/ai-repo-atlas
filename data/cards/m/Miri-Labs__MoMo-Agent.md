# Miri-Labs/MoMo-Agent

⭐ 66 · Swift · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Miri-Labs/MoMo-Agent) · [官网](https://momoagent.im) · 组织维护 · 中文 README

**运行在 Mac 上的个人 Agent，从手表录音生成跟进邮件与任务**

开源个人 Agent，主体运行在 Mac 上：用 Apple Watch 或蓝牙耳机录对话，Mac 端用 Core ML 本地转写并区分说话人，将决定与承诺整理为 Markdown 记忆笔记，并主动弹出跟进邮件、日历邀请或 GitHub 草稿 PR 卡片，发送前需用户明确批准。iPhone 提供配对与查看界面。云端模型接入 Codex、Claude 或兼容 API，费用由服务商决定。限制：需 Apple silicon Mac（macOS 15+）、iOS 18+，初始语音模型下载约 1.41 GB，语音匹配可能出错需对照音频核对。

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
- Apple Watch/蓝牙耳机录音，iPhone 本地网络/Tailscale 同步到 Mac
- 主动弹出跟进卡片：邮件、日历邀请、草稿 PR，发送前需批准
- Memories 中按项目/人浏览 Markdown 笔记，引用可回放原始音频

## 适用场景

- 会后自动生成承诺事项的跟进邮件与日历邀请
- 把与同事的 lunch chat 决定整理成草稿 PR
- 按项目或人物回查过往对话与决定
- 每日简报查看欠团队的待办事项并写入 Apple Reminders

## 场景标签

`语音识别` `知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: MoMo is an open-source personal agent that runs on your Mac. Record a conversation with your Apple Watch or Bluetoot
> L64: |Local transcription|Your Mac uses Core ML to transcribe audio and distinguish speakers. There is no per-minute fee
> L65: |Chat, briefings, and memory|Your Mac runs the agent. If you use a cloud model, its provider receives relevant cont

## 星数曲线

```mermaid
xychart-beta
    title "Miri-Labs/MoMo-Agent 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 69
    line [31, 32, 37, 39, 41, 42, 43, 48, 49, 51, 52, 53, 54, 57, 59, 60, 65, 66]
```

2026-12-02 31 → 2027-01-01 66（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6c0966a06329` · [字段定义](../../DATASET.md)*
