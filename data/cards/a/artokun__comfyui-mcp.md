# artokun/comfyui-mcp

⭐ 1,025 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护

**让任意 LLM 通过 MCP 驱动 ComfyUI 生成图像/视频/音频的控制面**

一个 local-first 的 MCP 服务器加 ComfyUI 侧边栏 Agent 面板：自然语言编辑实时节点图、编写并运行工作流、生成图像/视频/音频、管理模型与自定义节点。包含 38 个 MCP 工具、42 个 AI 技能、56 个安装包、11 个 slash 命令、4 个自主 Agent 与 3 个 hooks。可在 Claude/ChatGPT 订阅、Gemini 登录、Ollama 本地模型或任一 OpenAI 兼容端点上运行，同一配置覆盖本地、局域网、VPS 与 Comfy Cloud。需已安装 ComfyUI，以 npx 方式运行，支持 macOS/Linux/Windows。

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

- 38 个 MCP 工具与 42 个 AI 技能（模型指南、工作流配方、故障排查）
- Agent 面板逐节点编辑实时 ComfyUI 图，执行前询问是否消耗付费 API 额度
- VRAM watchdog hook 在执行前检查 GPU 剩余显存
- LLM Arena 在真实 ComfyUI 任务上对模型打分

## 适用场景

- 用自然语言让 AI 搭建并迭代 ComfyUI 工作流出图
- 离线环境用 Ollama 本地模型驱动 ComfyUI 生成
- 诊断工作流失败原因并应用修复
- 批量参数扫描生成（cfg、sampler、steps、seed）

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L63: `comfyui-mcp` is **local-first**. A self-hosted ComfyUI on Mac/Linux/Windows is the primary target, and the same ag

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 940 --> 1032
    line [947, 952, 957, 960, 961, 965, 967, 971, 975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025]
```

2026-11-23 947 → 2026-12-22 1,025（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e03344961d07` · [字段定义](../../DATASET.md)*
