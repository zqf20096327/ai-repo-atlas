# artokun/comfyui-mcp-panel

⭐ 153 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 组织维护 · 中文 README

**嵌入 ComfyUI 侧边栏的 AI agent 面板，用自然语言操控画布**

comfyui-mcp 项目的面板 UI：将 AI agent（Claude 或 ChatGPT 订阅，无需 API key）接入 ComfyUI，通过固定 `panel_*` 工具白名单读取与编辑实时画布——增删节点、连线、改参数均可一键撤销；支持一次性加载工作流、经 ComfyUI-Manager 安装自定义节点并自动重启续接、会话回滚、将工作流转为一键运行的微应用，面板翻译为 12 种语言。依赖 Node ≥ 22 与已登录的 provider CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言驱动实时画布：`panel_*` 固定白名单工具，所有编辑经 LiteGraph 支持 Ctrl+Z 撤销
- Claude/ChatGPT 订阅登录即可运行，无需 API key；provider 不就绪时自动切换
- 安装自定义节点→重启→自动重连并续接任务
- 工作流可封装为一键运行的微应用，支持本地或 RunPod

## 适用场景

- 用一句提示词构建并运行 Flux 文生图工作流
- 让 agent 代为布置节点、连线、调参数并随时撤销
- 一键安装模型家族的安装包并加载配套工作流
- 把常用工作流转成可分享的微应用

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L42: agent-native control plane for ComfyUI (MCP server + agent orchestrator). Full documentation at

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 141 --> 154
    line [142, 143, 144, 145, 146, 147, 148, 149, 151, 153, 153]
```

2026-11-24 142 → 2026-12-23 153（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `b26eba4cf87f` · [字段定义](../../DATASET.md)*
