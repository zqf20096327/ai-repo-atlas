# ggml-org/llama.vscode

⭐ 1,584 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ggml-org/llama.vscode) · 组织维护

**VS Code 本地 LLM 代码/文本补全与 Agent 扩展**

ggml-org 维护的 VS Code 扩展，提供本地 LLM 输入自动补全（FIM）、AI 聊天与 Llama Agent 编码代理。通过 llama.cpp server 作为后端运行本地 GGUF 模型，按 VRAM 档位给出推荐启动参数，也支持外部模型（如 OpenRouter）。扩展支持从 Hugging Face 直接搜索下载模型、按用途分组模型 env、接入 VS Code 内 MCP 服务器工具，并内置 9 个工具的 Agent 与 Telegram bot 远程访问。另以 llama.vim 支持 Vim/Neovim。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 FIM 补全：Tab 接受建议、按行/按词接受、性能统计显示
- Ring context 复用开放文件与 yank 文本，低配硬件支持大上下文
- Llama Agent 内置 9 个工具，支持 MCP 工具与自定义 JS 工具
- 扩展内直接搜索下载 Hugging Face 模型，按 env 分组管理多模型

## 适用场景

- 在 VS Code 中用本地模型获得代码补全与聊天
- 在消费级硬件上按 VRAM 档位配置本地 FIM 模型
- 用带 MCP 工具的 Agent 在编辑器内执行编码任务
- 通过 Telegram bot 在手机上调用本地 Agent

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Local LLM-assisted text completion, chat with AI and agentic coding extension for VS Code
> L21: - Llama Agent for agentic coding
> L163: The extension aims to be very simple and lightweight and at the same time to provide high-quality and performant l

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/llama.vscode 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1562 --> 1586
    line [1564, 1566, 1565, 1566, 1565, 1566, 1567, 1568, 1570, 1571, 1573, 1574, 1576, 1577, 1580, 1582, 1580, 1583, 1584]
```

2026-12-03 1,564 → 2027-01-01 1,584（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0e4c76955cb` · [字段定义](../../DATASET.md)*
