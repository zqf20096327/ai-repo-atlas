# artokun/comfyui-mcp-panel

⭐ 155 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/artokun/comfyui-mcp-panel) · [官网](https://comfyui-mcp.artokun.io/docs/panel) · 个人维护 · 中文 README

**ComfyUI 侧边栏 AI Agent：自然语言驱动画布编辑工作流**

作为 ComfyUI 自定义节点嵌入侧边栏，通过后台 comfyui-mcp 编排器让 Claude 或 ChatGPT（用户自有订阅，无需 API key）查看并实时编辑当前画布图：增删连线节点、一次性加载工作流、经 ComfyUI-Manager 安装自定义节点并自动重启重连、将工作流转为一键微应用。所有图操作经固定 panel_* 白名单，编辑可 Ctrl+Z 撤销。支持 12 种界面语言，可部署至 RunPod GPU。安装方式为 ComfyUI-Manager 或 git 克隆。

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

- 自然语言驱动 ComfyUI 画布：添加/连线/布局节点，全部可撤销
- Claude 或 ChatGPT 订阅登录即用，无需 API key
- 安装器包与技能发现，一键加载本地 GPU 工作流
- 回滚图代码、会话分叉与双重快速回退

## 适用场景

- 用对话让 agent 搭建并运行 Flux 文生图工作流
- 把已有工作流封装成一键运行的微应用
- 通过 agent 安装自定义节点并自动重启恢复任务

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: **An autonomous AI agent embedded in the ComfyUI sidebar that drives your canvas — now on EITHER
> L41: Part of the **comfyui-mcp** project — the local-first,
> L66: |**Live-canvas building**|The agent adds, wires, moves, retitles, colors, collapses, groups, and lays out nodes on 

## 星数曲线

```mermaid
xychart-beta
    title "artokun/comfyui-mcp-panel 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 143 --> 156
    line [144, 145, 146, 147, 148, 149, 151, 153, 155, 155]
```

2026-11-28 144 → 2026-12-27 155（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c917e64ab771` · [字段定义](../../DATASET.md)*
