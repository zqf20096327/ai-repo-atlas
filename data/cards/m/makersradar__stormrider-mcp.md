# makersradar/stormrider-mcp

⭐ 10 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/makersradar/stormrider-mcp) · [官网](https://makersradar.github.io/stormrider-mcp/) · 个人维护

**给 MCP agent 提供 Windows 桌面实时视觉与操作的本地服务器**

面向 Windows 10/11 的 MCP 服务器与本地 hub，让 Claude Code、Cursor、Codex、Gemini CLI 等 MCP 客户端或其内置语音 agent 能查看桌面、按描述定位控件、模拟鼠标操作并验证结果。视觉链路由 UI Automation 树、本地 OCR 与 2B GUI grounding 模型（经 Ollama）构成，结果以紧凑文本返回，仅按需传图；支持用户接管、Esc-Esc 停止、后台 UIA 模式与本地语音输入（faster-whisper）。MIT 许可，经 uvx/pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地视觉链路：UIA 树 + OCR（~50 ms）+ 2B GUI 模型（~0.3 s）
- 120 Hz 鼠标电机与 reflex_act 组合动作（查找+移动+点击+等待，~0.5–1 s）
- 后台模式仅经 UI Automation 操作，不占用真实鼠标键盘
- 内置 agent 与语音模式，支持 OpenRouter/OpenAI/Gemini/Anthropic/Ollama/LM Studio

## 适用场景

- 让 Claude Code 或 Cursor 直接操作 Windows 应用完成点击输入任务
- 无障碍树缺失的应用（Electron/游戏）中按描述定位 UI 元素
- 本地语音口述控制 PC，音频不出本机

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Real-time computer use for any AI agent, on Windows, with local vision.** Stormrider is an MCP server and local hu
> L6: that lets Claude Code, Cursor, Codex, Gemini CLI or any other MCP client — or its own built-in voice agent —
> L57: claude mcp add stormrider -- uvx stormrider-mcp

## 星数曲线

```mermaid
xychart-beta
    title "makersradar/stormrider-mcp 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 11
    line [4, 6, 9, 8, 9, 10, 10]
```

2026-12-19 4 → 2026-12-29 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4fdf7b0e3302` · [字段定义](../../DATASET.md)*
