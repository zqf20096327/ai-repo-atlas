# unswitch-agent/unswitch

⭐ 60 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/unswitch-agent/unswitch) · [官网](https://www.unswitch.com) · 组织维护

**本地优先的个人 AI 助手：整理邮件日历并需用户批准操作**

面向个人用户的桌面 AI 助手，运行于 macOS、Windows（需 WSL 2）和 Linux，可将用户选定的笔记、邮件、日历事件生成会议简报，并提供 Today 页、聊天、任务、文件瓷贴等功能。默认本地优先：聊天、转录与记忆加密存储，本地模型下载校验 SHA-256 并在无网络沙箱中运行；发送邮件、删除、修改主机文件夹等操作默认 Ask first 审批。可选离线模型（llama-server）或云服务商，Windows 端自动安装约 570 MB 本地模型（有 NVIDIA 显卡时）。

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

- 本地优先：聊天/转录/记忆加密，本地模型校验 SHA-256 并在沙箱中离线运行
- 发送邮件、删除等敏感操作默认 Ask first 审批卡片
- 接入 Gmail、Outlook、Drive、Slack、Notion、iCloud 及自定义 MCP 服务器
- 支持本地语音转录（Whisper/tinyasr）与本地语音合成、语义搜索

## 适用场景

- 开会前从自己的邮件和笔记生成会议简报与待决事项
- 在本地离线环境下使用助手并保持数据不出本机
- 通过审批卡片控制 AI 代发邮件、删除文件等操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Unswitch is an experimental, open-source, local-first personal assistant. It runs on your computer with your choice 
> L41: - **Human-in-the-loop approvals:** Sending emails or messages, sharing files, deleting items, modifying host folder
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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1862313961fa` · [字段定义](../../DATASET.md)*
