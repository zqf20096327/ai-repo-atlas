# thekaifansari01/Jarvis-OS-Agent

⭐ 20 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/thekaifansari01/Jarvis-OS-Agent) · [官网](https://jarvis-os-agent.vercel.app/) · 个人维护

**Windows 上的自主 AI 操作代理：语音控制电脑与安卓设备**

面向 Windows 10/11 的开源桌面代理，执行跨操作系统的多步骤任务：控制 PC GUI、管理 Gmail/WhatsApp/Telegram/日历、通过 Termux:API 操控安卓手机，并提供五层本地记忆与 BM25+向量混合 RAG。支持执行中实时打断修正（语音/Ctrl+Shift+J/Telegram）、MCP 接入 18,000+ 工具服务器、唤醒词语音管线。README 称在 4 GB RAM 无 GPU 的 2012 年 i5 笔记本上验证过。提供 PowerShell 一键安装与 git clone 手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行中实时打断并原地修订计划，保留已完成步骤
- 五层本地记忆 + BM25/向量混合 RAG，CPU 本地嵌入零 API 成本
- MCP 原生接入，`jarvis mcp add` 热加载工具服务器
- 双引擎语音管线：唤醒词、STT、词级同步 TTS

## 适用场景

- 用语音对电脑下指令完成代码搭建与测试等多步任务
- 通过 Telegram 远程控制 PC 与安卓手机（含 OTP 自动剪贴板）
- 在低配硬件上本地运行带长期记忆的桌面代理
- 接入 MCP 工具服务器扩展自动化能力

## 场景标签

`GUI 自动化` `AI 助手` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Not a chatbot. An open-source autonomous AI operating system for Windows.**
> L19: Most AI tools stop at text generation or trap you inside a single editor. **Jarvis OS Agent** is a local-first Wind

## 星数曲线

```mermaid
xychart-beta
    title "thekaifansari01/Jarvis-OS-Agent 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 12 --> 21
    line [13, 14, 15, 16, 17, 18, 20, 20]
```

2026-11-22 13 → 2026-12-21 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c09b6eee948e` · [字段定义](../../DATASET.md)*
