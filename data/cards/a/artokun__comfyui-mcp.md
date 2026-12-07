# artokun/comfyui-mcp

⭐ 981 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 组织维护

**用任意 LLM 通过自然语言操控 ComfyUI 的 MCP 服务与侧边栏 Agent**

为 ComfyUI 提供 MCP 服务器与侧边栏 Agent 面板：按自然语言生成图像、视频与音频，逐节点编写和修改实时工作流图，管理模型与自定义节点，并运行/迭代工作流。支持 Claude、ChatGPT、Gemini、本地 Ollama 或任意 OpenAI 兼容端点；内置 38 个 MCP 工具、42 个 AI 技能、56 个安装包、4 个自主 Agent 与 VRAM 看门狗等钩子。默认以 stdio 运行，可经 --tunnel 暴露为带鉴权的 HTTP 服务；目标为本地自托管 ComfyUI，也支持 LAN/VPS/RunPod/Comfy Cloud。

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

- 38 个 MCP 工具与 42 个模型族技能（Flux/WAN/Qwen/ERNIE 等）
- 自然语言逐节点编辑实时 ComfyUI 图，支持回滚与多标签
- LLM Arena 在真实 ComfyUI 任务上对各模型打分
- VRAM 看门狗在执行前检查 GPU 剩余显存并告警

## 适用场景

- 用本地 Ollama 离线驱动 ComfyUI 生成图片
- 让 Agent 自动搭建并调试失败的工作流
- 对 cfg/sampler/seed 等参数做批量扫描生成
- 远程从本机操控 RunPod 或局域网内的 ComfyUI

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L12: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L65: **More than a bridge.** Most ComfyUI MCP servers are thin connectors. They forward a prompt and hand back an image.

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 849 --> 993
    line [861, 899, 910, 919, 924, 928, 931, 932, 935, 938, 943, 944, 947, 952, 957, 960, 961, 965, 967, 971, 975, 979, 981, 981]
```

2026-11-07 861 → 2026-12-07 981（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `3fcbc446f699` · [字段定义](../../DATASET.md)*
