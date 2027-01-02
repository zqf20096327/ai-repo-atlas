# unswitch-agent/unswitch

⭐ 58 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/unswitch-agent/unswitch) · [官网](https://www.unswitch.com) · 个人维护

**本地优先的个人 AI 助手：整理笔记邮件日历生成会议简报**

运行在用户自己电脑上的开源本地优先个人助手，覆盖 macOS、Windows（经 WSL）与 Linux。它将用户授权的笔记、邮件、日历事件整理为晨间简报与会议简报，提供 Start 页与磁贴自定义界面、聊天问答、任务/收件箱/日历管理、个人记忆与用户自定义 Skills。默认采用 Ask first 人工审批，代码执行在 Gondolin Linux VM 沙箱内，本地模型与转录在无网络沙箱中离线运行，密钥存于 AES-256-GCM 加密保险库。可选择离线模型或云服务商接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：聊天、转录、记忆、附件加密存储，默认 Ask first 审批
- 支持离线语音转录（Whisper/tinyasr）与本地离线聊天模型（llama-server）
- 连接 Gmail、Outlook、Drive、Slack、Notion 及自定义 MCP 服务器
- 代码执行运行于 Gondolin Linux VM，进程受 macOS Seatbelt / Linux Bubblewrap 沙箱限制

## 适用场景

- 开会前用自己授权的笔记和邮件生成会议简报与决策清单
- 在本地离线环境下处理邮件、日历和任务并逐项审批发送动作
- 通过磁贴持续跟踪个人项目、票务趋势等自定义信息看板

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L3: Unswitch is an experimental, open-source, local-first personal assistant. It runs on your computer with your choice 
> L29: Unswitch connects to Gmail, Outlook, Calendar, Drive, OneDrive, Slack, Notion, iCloud, Proton Mail, Yahoo Mail, and
> L46: - **Offline voice, search, and chat models:** Whisper and tinyasr transcription, Kokoro-82M (`Apache-2.0`, GPL-free

## 星数曲线

```mermaid
xychart-beta
    title "unswitch-agent/unswitch 星数(近 13 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 63
    line [4, 6, 8, 12, 15, 16, 17, 27, 31, 56, 57, 58, 58]
```

2026-12-13 4 → 2027-01-02 58（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6fbd3319e634` · [字段定义](../../DATASET.md)*
