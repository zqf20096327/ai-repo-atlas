# artokun/comfyui-mcp

⭐ 1,066 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/artokun/comfyui-mcp) · [官网](https://comfyui-mcp.artokun.io/docs) · 个人维护 · 中文 README

**用任意 LLM 驱动 ComfyUI 的 MCP 服务器与侧栏 agent 面板**

为 ComfyUI 提供 MCP 服务器加侧栏 agent 面板：通过自然语言生成图像、视频与音频，逐节点编写和修改当前打开的工作流图，管理模型与自定义节点。支持 38 个 MCP 工具、42 个 AI 技能、56 个安装包与 12 个斜杠命令；同一配置可指向本地、LAN、VPS 或 Comfy Cloud。以 npm 包分发，另提供 Mac/Windows/Linux 桌面应用；需先运行 ComfyUI，终端用法需 Node.js 24。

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

- 38 个 MCP 工具与 42 个模型族技能（Flux/WAN/LTX/Qwen 等）
- 实时编辑打开中的 ComfyUI 工作流图，支持 Keep/Go back 回滚
- 多后端接入：Claude/ChatGPT 订阅、Gemini 登录、Ollama 本地模型或任意 OpenAI 兼容端点
- 内置 LLM Arena 在真实 ComfyUI 任务上对各模型打分

## 适用场景

- 在 ComfyUI 侧栏用对话生成并迭代工作流
- 在 Claude Code 里用 MCP 工具直接生成图片
- 批量参数扫描与失败工作流的根因诊断
- 通过 --tunnel 把本地 ComfyUI 暴露为远程 MCP 连接器

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: **The local-first, agent-native control plane for ComfyUI.** An MCP server plus a live sidebar agent that generates
> L96: **What it does.** `comfyui-mcp` authors and edits the graph node by node, runs and iterates on workflows, manages m

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 966 --> 1075
    line [975, 979, 981, 986, 995, 999, 1002, 1009, 1010, 1012, 1016, 1017, 1020, 1024, 1025, 1029, 1032, 1036, 1041, 1042, 1044, 1063, 1066, 1066]
```

2026-12-03 975 → 2027-01-02 1,066（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `df5e3f336447` · [字段定义](../../DATASET.md)*
