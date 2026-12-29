# artokun/comfyui-mcp

⭐ 1,044 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护

**让任意 LLM 通过 MCP 驱动 ComfyUI 生成与改图的控制面**

为 ComfyUI 提供 MCP 服务器加侧边栏 Agent 面板：在画布旁以自然语言读取本地安装环境、逐节点构建和修改工作流、执行渲染并产出图像/视频/音频，同时管理模型与自定义节点。支持接入 Claude、ChatGPT、Gemini 订阅、Ollama 本地模型或任意 OpenAI 兼容端点，内置 LLM Arena 在真实 ComfyUI 任务上为各模型打分。以桌面应用、npx 运行的独立 MCP 服务器或 Claude Code 插件三种形态分发，前置条件是 ComfyUI 已在运行。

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

- 38 个 MCP 工具、42 个 AI 技能、12 个斜杠命令与 4 个自主 agent
- 对当前打开的画布图做逐节点编辑，改动可 Keep 或回退
- 一套配置连接本地、LAN、VPS 或 Comfy Cloud，支持 --tunnel 鉴权 HTTP 接入
- 56 个一键安装包（installer packs）捆绑自定义节点、模型 URL 与工作流

## 适用场景

- 在 ComfyUI 侧边栏用对话构建和调整工作流并出图
- 在 Claude Code 中作为 MCP 服务器按提示词自动选 checkpoint、建工作流、返回图片
- 本地无订阅时用 Ollama 离线模型驱动 ComfyUI
- 批量扫参出图、工作流 diff 对比与失败诊断

## 场景标签

`图像生成` `视频生成` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L36: > ### Now available: the ComfyUI Agent Panel on ComfyUI-Manager & the Comfy Registry
> L94: `comfyui-mcp` is **local-first**. A self-hosted ComfyUI on Mac/Linux/Windows is the primary target, and the same ag

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 960 --> 1051
    line [967, 971, 975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025, 1029, 1032, 1036, 1041, 1042, 1044, 1044]
```

2026-11-30 967 → 2026-12-29 1,044（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e6447f95aabf` · [字段定义](../../DATASET.md)*
