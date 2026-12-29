# kumarjayaranga/Agent-Pepa

⭐ 16 · HTML · 推送 2026-12-25 · [GitHub](https://github.com/kumarjayaranga/Agent-Pepa) · 个人维护

**把 PC 变成 Code Lyoko 风格控制室来运行 Claude Code 个人 AI 助理**

个人项目：在 Linux/WSL2 上运行 Claude Code，通过 Telegram、WhatsApp（whatsapp-web.js）和浏览器控制台三条通道共用一个聊天会话。提供 2D 助手地图、上下窗口（生命值）计量、用量/限额面板（Energy）、Sector 5 设置页与故障监视器（X.A.N.A.）。支持消息中途修正/停止/排队、子代理分步直播、按任务自动选模型与备份大脑回退、本地 llama.cpp 大脑、语音输入（本地 Whisper/Piper）、定时任务与 restic 备份。Web 服务仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram/WhatsApp/浏览器三通道共享聊天，子代理步骤实时可视
- AUTO 按任务自动选模型，Claude 限额时自动回退 GPT/Gemini/本地 llama.cpp
- 本地语音输入（faster-whisper）与 Piper 合成语音，不经云服务
- X.A.N.A. 监视器把限额、故障、磁盘压力等映射为地图上的红塔

## 适用场景

- 在自己的 PC 上搭建一个可从手机聊天的个人 AI 助理
- 实时观看 Claude Code 的子代理工作过程与资源占用
- 在 Claude 限额或故障时自动切换备用模型继续任务

## 场景标签

`编码 Agent` `AI 助手` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L3: **Agent Pepa** turns your PC into a *Code Lyoko*-inspired supercomputer control room for a personal AI agent.
> L25: - **One AI agent, three ways in:** Telegram (voice notes with local speech-to-text), WhatsApp (her own number as a
> L84: WhatsApp ─┼──► bot/pepa.py (Python, stdlib only) ──► claude -p  (Claude Code, in ~/pepa/workspace)

## 星数曲线

```mermaid
xychart-beta
    title "kumarjayaranga/Agent-Pepa 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-29"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 16, 16]
```

2026-12-05 10 → 2026-12-29 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c944926f2580` · [字段定义](../../DATASET.md)*
