# ThinkFlowLab/openSkydive

⭐ 370 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面代理：语音/文本/MCP 控制桌面操作**

免费开源桌面代理，支持 macOS、Windows 与 Linux，用户说出或输入任务后由代理在应用中点击和键入完成操作。支持任意模型：云模型（OpenRouter 默认、OpenAI）、本地模型（Ollama、LM Studio）或无需密钥的 Demo 模式；Claude Code、Codex、Cursor 等 MCP 客户端也可驱动它。通过一次模型调用执行多步操作，并可将本地模型用于移动目标的自主点击。提供 DMG/exe/deb 安装包，含安装校验、--doctor 自检命令与语音对话（Gemini/GPT Realtime，预览）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持语音、文本或 MCP 客户端驱动桌面操作
- 支持云模型与本地模型（Ollama/LM Studio）
- 一次模型调用可执行多个步骤，提供 Benchmarks 对比数据
- 提供 SHA256 校验与 --doctor 设置自检命令

## 适用场景

- 用一句话让代理操作桌面应用完成重复任务
- 在本地用 Ollama/LM Studio 模型离线控制桌面
- 让 Claude Code/Cursor 等 MCP 客户端驱动桌面代理

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.
> L116: 1. **Choose a model.** Pick **Cloud model** or **Your own model**, then a provider or server. To use another model

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 405
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370]
```

2026-12-17 12 → 2026-12-26 370（+358）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `922fd9e5054f` · [字段定义](../../DATASET.md)*
