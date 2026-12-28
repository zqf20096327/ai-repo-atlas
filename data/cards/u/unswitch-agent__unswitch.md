# unswitch-agent/unswitch

⭐ 31 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/unswitch-agent/unswitch) · [官网](https://www.unswitch.com) · 组织维护

**本地优先的个人 AI 助手，读写你的邮件日历并需人工审批**

运行在本机上的开源个人助手，用户自选离线模型或云端供应商，将自选的笔记、邮件与日历事件整理成会议简报。界面以 Start 页与可自定义 tiles 组织，含 Today、Calendar、Tasks、Projects、Inbox 标签页。支持 Gmail/Outlook/Notion/Slack 等连接与自定义 MCP 服务器、个人记忆、插件与 Markdown 技能、离线语音转录。敏感动作默认 Ask first，提供 AES-256-GCM 密钥库与 OS 级沙箱（Linux VM、Seatbelt/Bubblewrap）。提供 macOS/Linux/Windows 预构建安装。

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

- 人审机制：发邮件/删文件等动作默认需检查卡审批
- 本地离线栈：Whisper 转录、Kokoro-82M 语音、multilingual-e5-small 检索、可选 llama-server 本地模型，校验 SHA-256 并在网络禁用沙箱运行
- 连接 Gmail、Outlook、Drive、Slack、Notion、iCloud、Proton Mail 及自定义 MCP 服务器
- Gondolin Linux VM 与 Seatbelt/Bubblewrap 沙箱隔离代码执行

## 适用场景

- 开会有前用自己选的材料生成简报与今日决策清单
- 邮件和消息发出前逐条审批
- 在本地离线处理笔记与待办，不连云端模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Unswitch is an experimental, open-source, local-first personal assistant. It runs on your computer with your choice 
> L39: - **Human-in-the-loop approvals:** Sending emails or messages, sharing files, deleting items, modifying host folder
> L124: |**AI Models**|Connect **OpenRouter** (Zero Data Retention routing by default), **ChatGPT**, **Claude** (API key o

## 星数曲线

```mermaid
xychart-beta
    title "unswitch-agent/unswitch 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 33
    line [4, 6, 8, 12, 15, 16, 17, 27, 31]
```

2026-12-13 4 → 2026-12-28 31（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `58c8712800f8` · [字段定义](../../DATASET.md)*
