# web-casa/divemakeup

⭐ 674 · Go · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源跨平台桌面实时视觉指导与 AI Computer Use 伴生工具**

以 100% Go 编写的桌面应用，定位为 OpenAI Skydive 的开源替代，覆盖 macOS 14+、Windows 10/11 与 Linux（Wayland/X11）。核心机制：实时屏幕标注（LiveBar/白板笔画）、语音交互、AX/UIA+SoM+VLM 的视觉定位、L0–L3 分层模型路由与独立 STT/TTS；默认只读权限（M1），写操作需隔离审批窗口确认，内置 S01–S32 安全矩阵、操作日志回放与离线沙盒练习。BYOK 模式接入 Qwen、Gemini Live、OpenAI、豆包及本地 llama-server/Ollama，并提供 MCP 2.0 互操作；安装包约 30 MB，无 Electron/WebView。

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

- 实时屏幕标注与语音指导，默认只读，写操作需隔离审批
- 4 层 BYOK 模型路由（Realtime/L1 Decision/L2 Grounding/L3 Planner）与独立 STT/TTS
- 内置 llama-server GGUF 本地引擎，自动探测 Ollama/LM Studio
- MCP 2.0（stdio + loopback HTTP/SSE）与 Observe-First 守卫、<15ms 抢占式停止

## 适用场景

- 在桌面上获得逐步视觉指导与实时圈注讲解
- 让 AI 代理以最小权限代为操作桌面任务并可随时接管
- 用本地模型离线练习标注、无需 API key
- 通过 MCP 将桌面观察能力接入其他代理框架

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Dive Makeup — Open-source cross-platform Skydive alternative, real-time visual desktop tutor and controllable AI Co
> L25: If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need 
> L112: - **Zero Self-Pollution**: Excludes its own floating LiveBar and annotation windows via native OS capture filters 

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 120 --> 724
    line [170, 674]
```

2026-12-18 170 → 2026-12-19 674（+504）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dd187b8365a4` · [字段定义](../../DATASET.md)*
