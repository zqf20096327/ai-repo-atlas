# unswitch-agent/unswitch

⭐ 58 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/unswitch-agent/unswitch) · [官网](https://www.unswitch.com) · 组织维护

**本地优先的个人 AI 助手：整合邮件/日历/笔记并需人工批准**

Unswitch 是一个开源、本地优先的个人助手应用，运行在用户自己的电脑上，可选用离线模型或云端提供商。它将用户选择的笔记、邮件和日历事件整理为会议简报，提供 Start 页、Today 简报、日历/收件箱/任务等界面，并支持自定义 tiles。关键机制包括：聊天、记录、附件的本地加密，发送邮件/删除等操作的 human-in-the-loop 审批卡片，OS 级沙箱执行（Seatbelt/Bubblewrap/Gondolin VM），以及 Whisper/Kokoro/llama-server 等本地离线模型组件。安装提供预构建脚本与源码构建两条路径，Windows 依赖 WSL 2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地优先与加密存储，AES-256-GCM 密钥库接入系统密钥链
- human-in-the-loop 审批卡：发送/删除/共享默认 Ask first
- OS 强制沙箱：Gondolin Linux VM 与 Seatbelt/Bubblewrap 隔离进程
- 离线语音、搜索与聊天模型（Whisper、Kokoro-82M、llama-server）

## 适用场景

- 把邮件、笔记和日历整合成每日晨报与会议简报
- 本地运行隐私优先的个人助手，数据不出本机
- 对 AI 代发邮件、删改文件等敏感操作逐一审批

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Unswitch is an experimental, open-source, local-first personal assistant. It runs on your computer with your choice 
> L27: Unswitch connects to Gmail, Outlook, Calendar, Drive, OneDrive, Slack, Notion, iCloud, Proton Mail, Yahoo Mail, and
> L124: |**AI Models**|Connect **OpenRouter** (Zero Data Retention routing by default), **ChatGPT**, **Claude** (API key o

## 星数曲线

```mermaid
xychart-beta
    title "unswitch-agent/unswitch 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 63
    line [4, 6, 8, 12, 15, 16, 17, 27, 31, 56, 57, 58]
```

2026-12-13 4 → 2027-01-01 58（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f7836c489eef` · [字段定义](../../DATASET.md)*
