# Miri-Labs/MoMo-Agent

⭐ 66 · Swift · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Miri-Labs/MoMo-Agent) · [官网](https://momoagent.im) · 组织维护 · 中文 README

**自托管的个人 Agent：录对话、记决策、代跟进**

运行于 Mac 的开源个人 Agent：通过 Apple Watch 或蓝牙耳机录下对话，Core ML 在本地完成转录与说话人区分（无按分钟费用），自动生成项目/人物的 Markdown 笔记，并在 Mac 端主动弹出跟进卡片（如待发送邮件、日历邀请、GitHub 草稿 PR），发送前需用户显式批准。数据经本地网络、Tailscale 或加密中继同步。需要 Apple silicon Mac（macOS 15+）、iOS 18+ iPhone，语音模型初始下载约 1.41 GB；云端模型接入按供应商计费。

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

- Core ML 本地转录与说话人区分，无按分钟费用
- Apple Watch/蓝牙耳机录音，iPhone 经 Tailscale 或本地网络同步到 Mac
- 主动弹出跟进卡片：邮件、日历邀请、GitHub 草稿 PR，发送前需批准
- Obsidian 风格 Markdown 记忆库，附引用可回放原始音频

## 适用场景

- 喝咖啡聊完天后自动准备好承诺过的邮件和日历邀请
- 回顾我欠团队什么任务、为什么改期
- 开发者在午餐聊天后自动获得待审的草稿 PR

## 场景标签

`AI 助手` `知识库管理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: MoMo is an open-source personal agent that runs on your Mac. Record a conversation with your Apple Watch or Bluetoot
> L64: |Local transcription|Your Mac uses Core ML to transcribe audio and distinguish speakers. There is no per-minute fee
> L65: |Chat, briefings, and memory|Your Mac runs the agent. If you use a cloud model, its provider receives relevant cont

## 星数曲线

```mermaid
xychart-beta
    title "Miri-Labs/MoMo-Agent 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 69
    line [31, 32, 37, 39, 41, 42, 43, 48, 49, 51, 52, 53, 54, 57, 59, 60, 65, 66, 66]
```

2026-12-03 31 → 2027-01-02 66（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49bf89b6fc96` · [字段定义](../../DATASET.md)*
