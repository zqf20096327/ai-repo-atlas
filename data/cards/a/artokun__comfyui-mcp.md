# artokun/comfyui-mcp

⭐ 1,042 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 组织维护 · 中文 README

**为 ComfyUI 接入任意 LLM 的 MCP 服务器与侧边栏 Agent**

为 ComfyUI 提供 MCP 服务器与侧边栏 Agent 面板：读取本地已装模型与节点，在画布上逐节点生成/编辑工作流，执行图像、视频、音频生成，并管理模型与自定义节点。可用 Claude/ChatGPT/Gemini 订阅、Ollama 本地模型或任一 OpenAI 兼容 API key 驱动；内置 38 个 MCP 工具、42 个 AI skills、56 个安装包、12 条 slash 命令、4 个自治 agent，并提供 LLM Arena 对各模型在 ComfyUI 任务上打分。以桌面应用或 npx 运行，需 ComfyUI 先行启动。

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

- 38 个 MCP 工具与 42 个模型族 skill（Flux/WAN/LTX/Qwen/ERNIE 等）
- 自然语言实时编辑已打开的 ComfyUI 工作流，变更可保留/回滚
- 支持订阅计划免 API key，或 Ollama/任一 OpenAI 兼容端点
- --tunnel 一键起认证 HTTP 服务器供 Claude Desktop 等远程客户端连接

## 适用场景

- 在 ComfyUI 侧边栏用对话生成图像/视频并自动搭建工作流
- 在 Claude Code 等客户端里通过 MCP 工具批量调参出图
- 用安装包一键部署 WAN/Qwen/Z-Image 等模型+节点+工作流组合

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L96: **What it does.** `comfyui-mcp` authors and edits the graph node by node, runs and iterates on workflows, manages m

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 953 --> 1050
    line [961, 965, 967, 971, 975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025, 1029, 1032, 1036, 1041, 1042]
```

2026-11-28 961 → 2026-12-27 1,042（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cc9911c0e9df` · [字段定义](../../DATASET.md)*
