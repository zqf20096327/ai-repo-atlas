# jjuniorexp-lang/OpenKobi

⭐ 3 · TypeScript · 推送 2026-12-02 · [GitHub](https://github.com/jjuniorexp-lang/OpenKobi) · 个人维护

**开源桌面 AI 助手：顶栏停靠、离线语音、本地/云模型**

基于 Electron + TypeScript 的桌面助手，驻留屏幕顶部的槽位（可切换为悬浮岛/角落）。功能覆盖音乐控制、任务提醒、桌面小组件、WhatsApp 通知应答、手机 QR 连接、MCP 连接器（GitHub/Notion/Home Assistant 等）。AI 部分：Vosk WASM 本地唤醒词、Piper 等离线神经语音，一键接入 Ollama 本地模型或自行填入 Groq/Gemini/Claude/OpenAI/Perplexity 密钥，并可把复杂任务委托给 Claude Code/Codex/Gemini CLI 代理。需 Node.js 20+，完整功能面向 Windows 10/11，macOS/Linux 为部分支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vosk 本地唤醒词与无网离线神经语音合成
- 一键 Ollama 本地模型（qwen2.5/llama3.2 系列）或 BYO Key 云端接入
- 原生 MCP 连接器（WhatsApp/E-mail/GitHub/Notion/Home Assistant 等）
- 12 种 Grok Bot 风格程序化 SVG 头像与 4 套全局主题

## 适用场景

- 在屏幕顶栏用葡萄牙语自然语言控制音乐、定时器和提醒
- 完全离线场景下用本地模型和离线语音与助手对话
- 通过 MCP 连接器让助手操作 GitHub、Notion、Home Assistant
- 用手机扫码在同一 Wi-Fi 下远程操控桌面助手

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Diga **"Ei, OpenKobi"**, use o atalho global ou abra o entalho para controlar música, tarefas, rotinas, widgets, IA 
> L79: - **IA local com 1 clique via Ollama:** suporte a modelos como `qwen2.5:3b`, `qwen2.5:1.5b`, `qwen2.5:7b` e `llama3
> L96: - **🧩 12 Widgets na área de trabalho:** `Relógio`, `Calendário`, `Clima`, `Tarefas`, `Lembretes`, `Atalhos`, `Notas

## 星数曲线

```mermaid
xychart-beta
    title "jjuniorexp-lang/OpenKobi 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `48900c10da96` · [字段定义](../../DATASET.md)*
