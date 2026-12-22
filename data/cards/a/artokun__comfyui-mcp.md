# artokun/comfyui-mcp

⭐ 1,025 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护

**用任意 LLM 通过 MCP 与侧栏 Agent 操作 ComfyUI**

为 ComfyUI 提供的 MCP server 与侧栏 Agent 面板：用自然语言生成图像/视频/音频、编写与运行工作流、逐节点编辑实时画布、管理模型与自定义节点。包含 38 个 MCP 工具、42 个 AI 技能、56 个安装包、11 个斜杠命令、4 个自主 Agent 与 3 个 hooks。支持本地 ComfyUI 自动检测，也可经一处配置指向 LAN/VPS/RunPod/Comfy Cloud。以 npm 包分发，npx 直接运行，另有 Claude Code 插件形式。依赖已安装的 ComfyUI 与任一 LLM 接入方式。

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

- 38 个 MCP 工具与 42 个模型家族技能（Flux/WAN/Qwen 等）
- 侧栏 Agent 在任意 LLM 上运行，含免费离线的 Ollama 本地模型
- 逐节点编辑实时 ComfyUI 画布与工作流回滚
- 内置 LLM Arena 按真实 ComfyUI 任务对各模型评分

## 适用场景

- 通过对话让 Agent 自动搭建并执行 ComfyUI 工作流
- 让 AI 自动诊断工作流失败原因并建议修复
- 一键安装模型与自定义节点的成套环境
- 在无 GPU 机器上通过代理驱动远程 ComfyUI

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L65: **More than a bridge.** Most ComfyUI MCP servers are thin connectors. They forward a prompt and hand back an image.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `34cb4a78f1c1` · [字段定义](../../DATASET.md)*
