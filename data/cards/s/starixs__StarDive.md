# starixs/StarDive

⭐ 1,587 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://stardive.ai) · 组织维护 · 中文 README

**跨平台原生语音桌面 AI agent：用语音/文字控制电脑屏幕**

从 Freefall 公开核心演化的开源语音桌面 agent，支持 macOS 与 Windows。默认 Foreground（Drive）模式直接接管鼠标键盘，可选 Background 模式经原生 AX/UIA 在不移动光标情况下执行；双击 Esc 随时停止。支持英文与普通话，BYOK 云模型 API key、自定义 OpenAI 兼容端点或本地 Ollama/vLLM，端侧 ASR（Qwen3-ASR/SenseVoice/Whisper），提供 Agent Island 浮动面板、单屏隔离、任务历史与 11 个 stdio MCP 工具。官方安装版走 Raixis 账号计费，源码构建免登录。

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

- Foreground(Drive)+Background(AX/UIA) 双执行模式，双击 Esc 即时停止
- BYOK/本地模型：Ollama、LM Studio、llama-server、vLLM 及任意 OpenAI 兼容端点
- 端侧语音识别：Qwen3-ASR / SenseVoice / 本地 Whisper，支持英文与普通话
- 严格单屏隔离与任务历史审计，11 个 stdio MCP 工具对接 Claude Code/Cursor/Codex

## 适用场景

- 语音指令让 agent 代为操作桌面应用（如整理幻灯片、生成清单）
- 本地模型环境下自托管语音桌面控制工作流
- 开发者通过 MCP 工具将桌面操作接入编码 agent
- 需要只共享单屏、随时可接管的安全试用场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  One sentence. Hands free. Cross-platform native voice desktop AI agent for macOS &amp; Windows (evolved from Freefa
> L61: |**Models, Local ASR &amp; Languages**|**English &amp; Mandarin**; BYOK, **Ollama / vLLM**, Codex CLI, on-device **
> L102: StarDive supports two execution modes and defaults to **Foreground (Drive)** mode for direct, reliable control, wi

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f48fd9d7096c` · [字段定义](../../DATASET.md)*
