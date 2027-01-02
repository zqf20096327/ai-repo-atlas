# starixs/StarDive

⭐ 1,651 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://stardive.ai) · 组织维护 · 中文 README

**macOS/Windows 开源语音桌面 AI 代理，语音或文字操控屏幕**

StarDive 是跨平台原生语音桌面 AI 代理，用户通过语音（英语/普通话）或文字下达指令，代理在屏幕上执行点击、输入等桌面操作，由 Freefall 公开历史独立演化而来。默认前台 Drive 模式（真实鼠标键盘输入、随时移动鼠标接管、双 Esc 停止），可选后台模式（原生 macOS AX / Windows UIA，不动光标）。支持严格单屏隔离、任务历史、FastBrain 本地感知（Swift Metal / D3D11）与 11 个 stdio MCP 工具对接编码代理。官方发行版需 Raixis 登录，源码构建仅 BYOK/本地模型、无需登录。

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

- 语音/文字操控桌面，Drive 前台真实输入 + Background 原生 AX/UIA 后台两种模式
- BYOK 多模型：Ollama / LM Studio / llama-server / vLLM / OpenAI 兼容端点 / Codex CLI
- 端侧 ASR：Qwen3-ASR / SenseVoice / 本地 Whisper，支持中英文
- 11 个 stdio MCP 工具对接 Claude Code、Cursor、Codex，单屏隔离与双 Esc 急停

## 适用场景

- 双手离开键盘，用语音让代理操作屏幕完成幻灯片、清单等任务
- 源码构建后接入自己的云端或本地模型做免登录桌面代理
- 通过 MCP 让 Claude Code / Cursor 等编码代理具备桌面操作能力

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7:  One sentence. Hands free. Cross-platform native voice desktop AI agent for macOS &amp; Windows (evolved from Freefa
> L53: Built on the public history of Freefall and independently engineered as a cross-platform open-source voice desktop 
> L100: ## Operating Modes

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 12 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1740
    line [49, 87, 283, 539, 708, 810, 922, 1031, 1416, 1521, 1587, 1587]
```

2026-12-21 49 → 2027-01-02 1,587（+1,538）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8cf8b8cefd90` · [字段定义](../../DATASET.md)*
