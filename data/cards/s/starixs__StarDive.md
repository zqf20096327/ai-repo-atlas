# starixs/StarDive

⭐ 1,521 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://stardive.ai) · 组织维护 · 中文 README

**macOS/Windows 开源语音桌面 AI Agent，语音或文字控制屏幕**

跨平台原生语音桌面 AI Agent，由 Freefall 公开历史独立演化而来，支持语音或文字（英文与中文普通话）控制屏幕。默认前台 Drive 模式（真实鼠标键盘输入、可随时鼠标接管、双 Esc 停止），可选后台 Background 模式（原生 macOS AX / Windows UIA，不移动光标）。本地低延迟感知（macOS Swift Metal、Windows D3D11 FastBrain），强制单屏共享隔离，提供 Agent Island 浮层与 A2UI 微件、任务历史审计。官方发行版使用 Raixis 账号与内置豆包模型；源码构建走 BYOK/本地模型，无需登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Drive（前台真实输入）+ Background（原生 AX/UIA 后台执行）双执行模式，双 Esc 随时接管
- BYOK 与本地模型路径：Ollama / vLLM / LM Studio / 任意 OpenAI 兼容端点 / Codex CLI，端侧 Qwen3-ASR / SenseVoice / Whisper 语音识别
- 11 个 stdio MCP 工具，供 Claude Code、Cursor、Codex 调用，带客户端单屏隔离
- 任务历史记录命令、所用应用与已批准步骤；语义不确定时自动阻止键鼠操作

## 适用场景

- 通过语音指令操作 Keynote 等桌面应用完成演示与整理任务
- 在源码构建下接入自有 API key 或本地 Ollama/vLLM 实现自托管桌面 Agent
- 为 Claude Code / Cursor 等编码 Agent 提供桌面控制 MCP 工具
- 多显示器环境下单屏共享、后台静默执行保持光标可用

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7:  One sentence. Hands free. Cross-platform native voice desktop AI agent for macOS &amp; Windows (evolved from Freefa
> L93: |**Cloud models**|BYOK / Local / Custom only: Ark, Qwen, DeepSeek, OpenAI, Anthropic, Gemini, OpenRouter (custom mo
> L61: |**Models, Local ASR &amp; Languages**|**English &amp; Mandarin**; BYOK, **Ollama / vLLM**, Codex CLI, on-device **

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1668
    line [49, 87, 283, 539, 708, 810, 922, 1031, 1416, 1521]
```

2026-12-21 49 → 2026-12-31 1,521（+1,472）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7a2269686e4` · [字段定义](../../DATASET.md)*
