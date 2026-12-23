# kar0777/KaroX

⭐ 11 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kar0777/KaroX) · 个人维护

**轻量编码 agent CLI：无头运行、聊天与 MCP 接任意模型**

Python 3.12+ 的编码 agent 命令行工具（uv 安装，包名 karox6，命令 karox），提供三种使用方式：无头模式 karox run 输出 JSON-lines 事件流供脚本与 CI 使用、交互式 karox chat（流式输出、会话恢复/分叉、diff 视图、撤销重做、文件与图片输入）、以及 karox mcp 将 agent 作为 MCP 服务器暴露给 ChatGPT/Claude web 等客户端。模型侧支持 OpenAI 兼容端点、OpenAI Responses、Anthropic 与 Gemini。安全机制包括破坏性命令需审批、MCP 输出密钥检查、根目录限制。README 标注当前为 beta，MCP 桥接与 TUI 仍在完善，行为与配置可能在稳定版前变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种使用方式：无头 run、交互 chat、MCP 服务器（stdio 或 HTTP）
- 支持 OpenAI 兼容端点、Anthropic、Gemini，含 DeepSeek、GLM 与本地 Ollama
- 无头模式输出 JSON-lines 事件流、保存会话与机器可读退出状态
- 安全机制：破坏性命令审批、MCP 输出密钥检查、根目录限制

## 适用场景

- 在 CI 或脚本中以无头模式让 agent 修复失败测试
- 在终端里与 agent 交互式聊天改代码，查看 diff 并撤销
- 把 agent 通过 MCP 接入 ChatGPT/Claude web 远程使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A small, fast coding-agent CLI — one sharp agent core for headless automation, interactive chat and MCP.
> L163: |Providers|OpenAI-compatible chat, OpenAI Responses, Anthropic and Gemini; any OpenAI-compatible endpoint, includi
> L171: ## Beta status

## 星数曲线

```mermaid
xychart-beta
    title "kar0777/KaroX 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-23"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2026-12-23 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `40d81c558e22` · [字段定义](../../DATASET.md)*
