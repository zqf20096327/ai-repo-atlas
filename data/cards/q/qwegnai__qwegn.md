# qwegnai/qwegn

⭐ 17 · Swift · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/qwegnai/qwegn) · [官网](https://qwegn.app) · 个人维护

**Apple Silicon 原生本地 LLM/VLM 推理引擎与量化工具包**

以 Swift 6.2 与 Metal 4 从零实现、无外部 C/Python 推理运行时的 Apple Silicon 推理引擎，提供本地聊天、OpenAI/Anthropic/Ollama 兼容 API、1M token 上下文、MoE 专家流式加载、FP16 Metal ViT 视觉/视频输入，并内置 Go 编写的编码 agent、本地 MCP 服务器与 5 个 agent 技能。通过 Homebrew cask、dmg/pkg 安装包或源码构建分发，模型从 Hugging Face 拉取。仅在 macOS 26.2+ 的 Apple Silicon Mac 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部 C/Python 运行时的 Swift+Metal 推理引擎与量化工具包
- OpenAI/Anthropic/Ollama 兼容本地 API 服务器与离线 /ui 工作台
- 内置编码 agent（4 种审批模式、7 种预设、Seatbelt 沙箱）
- 本地 MCP 服务器与 skills 套件，供 Claude Code/Codex/Cursor 等客户端接入

## 适用场景

- 在 Mac 上本地运行聊天与代码模型，无需云端 API
- 为编码 agent 提供低延迟的本地推理与 MCP 工具
- 将 MLX/safetensors 检查点直接接入本地服务器
- 在 16–32 GB 内存 Mac 上流式运行大型 MoE 模型

## 场景标签

`编码 Agent` `多模态` `推理引擎` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L14: **Qwegn** (`qwg` + `Qwegn.app`) is a native Apple Silicon inference engine and quantization toolkit built from scra
> L117: Qwegn ships a local MCP server (`POST /mcp` and `qwg mcp`) plus a standard `skills/` suite so **Claude Code**, **C
> L79: ```bash

## 星数曲线

```mermaid
xychart-beta
    title "qwegnai/qwegn 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-24", "2026-12-27"]
    y-axis "stars" 7 --> 18
    line [8, 9, 10, 11, 12, 13, 16, 17, 17]
```

2026-11-28 8 → 2026-12-27 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e21caa99aedb` · [字段定义](../../DATASET.md)*
