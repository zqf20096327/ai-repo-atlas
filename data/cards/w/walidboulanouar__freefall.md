# walidboulanouar/freefall

⭐ 41,480 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**面向 macOS/Win/Linux 用户的语音+屏幕操作 agent，可用任意模型**

Freefall 是一款语音与屏幕 agent 桌面应用：将屏幕流和语音输入喂给规划模型，边说边执行点击、输入等操作，快速判断交给轻量决策模型，大模型只负责规划；每条命令经过安全闸门，Esc 两次停止。模型可选 OpenAI、Anthropic、Gemini、OpenRouter 或本地模型（Ollama/LM Studio/vLLM 等 OpenAI 兼容服务），适配器为纯 HTTP 客户端，无厂商 SDK。macOS 需 macOS 14+ Apple silicon，未支持 Intel；Windows/Linux 为 preview。提供 DMG/MSI/AppImage、一行安装脚本、源码构建与 Python CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音+屏幕流驱动的实时桌面操作，边说边执行
- 任意模型接入：OpenAI/Anthropic/Gemini/OpenRouter/Ollama/LM Studio/vLLM
- 本地 Whisper 语音转写（127.0.0.1），命令语法无需模型调用
- MCP server 供 Claude Code/Codex/Cursor 等 agent 调用

## 适用场景

- 用语音让 agent 代为操作桌面应用
- 通过 ChatGPT 订阅或本地模型驱动屏幕自动化
- 让其他 AI agent 通过 MCP 观察屏幕并发送命令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L124: - **Any model.** One `vendor:model` string picks the planner: OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM St

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 45470
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480]
```

2026-12-16 1,577 → 2026-12-24 41,480（+39,903）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `126d939d64b8` · [字段定义](../../DATASET.md)*
