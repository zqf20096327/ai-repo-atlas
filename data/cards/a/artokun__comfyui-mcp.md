# artokun/comfyui-mcp

⭐ 1,041 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护

**用任意 LLM 驱动 ComfyUI 生成图像/视频/音频的 MCP 服务器与侧边栏 Agent**

为 ComfyUI 提供的 MCP 服务器加侧边栏 Agent 面板：通过 38 个 MCP 工具与 42 个 AI 技能，让 LLM 读取本地已装节点、编写并运行工作流、按自然语言编辑实时图、管理模型与自定义节点，覆盖图像/视频/音频生成。可接入 Claude、ChatGPT、Gemini、Ollama 本地模型或 OpenAI 兼容端点，支持本地、LAN、VPS、Comfy Cloud 四种部署，内置 LLM Arena 对模型在 ComfyUI 任务上打分，VRAM watchdog 在执行前检查显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个 MCP 工具、42 个 AI 技能、56 个安装包、12 个斜杠命令
- 支持 Claude/ChatGPT/Gemini/Ollama 本地模型及 OpenAI 兼容端点
- 内置 4 个自治 Agent（探索/调试/优化/研究节点包）
- --tunnel 一键生成带认证的远程 HTTP 端点

## 适用场景

- 用自然语言让 Agent 帮我搭 ComfyUI 工作流并出图
- 在订阅账号上跑 Claude/ChatGPT，不用单独买 API key
- 完全离线用本地模型驱动 ComfyUI 生成
- 自动诊断工作流失败原因并给出修复建议

## 场景标签

`图像生成` `视频生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L33: > An autonomous AI agent in your ComfyUI sidebar, running **on Claude, ChatGPT, Gemini, or ANY local/hosted LLM** (
> L67: **More than a bridge.** Most ComfyUI MCP servers are thin connectors. They forward a prompt and hand back an image.

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 952 --> 1049
    line [960, 961, 965, 967, 971, 975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025, 1029, 1032, 1036, 1041]
```

2026-11-27 960 → 2026-12-26 1,041（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `efcd4fef925e` · [字段定义](../../DATASET.md)*
