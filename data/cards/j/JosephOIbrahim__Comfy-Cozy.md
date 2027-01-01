# JosephOIbrahim/Comfy-Cozy

⭐ 25 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/JosephOIbrahim/Comfy-Cozy) · 个人维护

**ComfyUI 的自然语言 AI copilot：编辑工作流并支持撤销**

以 MCP 服务器与 ComfyUI 扩展形式提供的工具：用户用自然语言编辑 ComfyUI 工作流（调整 CFG、步数、采样器、接入模型、修复缺失节点），检查后在本地 GPU 上运行，每次修改可撤销，每次渲染保存报告；运行约 30 次后依据用户历史调整参数选择。提供 134 个工具，可由 Claude Code/Desktop 驱动，也可在终端以 API key 或本地模型运行；聊天面板可作为 ComfyUI 左侧边栏安装。需 Python 3.10+、正在运行的 ComfyUI 和一个 AI provider。Beta 阶段，MIT 许可，部分设计有 pending 专利申请。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言编辑工作流且每步可撤销
- 提供 134 个 MCP 工具，可由 Claude Code/Desktop 驱动
- 支持本地运行 Ollama（无需 API key）
- comfy-cozy doctor / diagnose 自检与渲染诊断命令

## 适用场景

- 用对话调整 ComfyUI 出图参数与采样器设置
- 自动检测并修复工作流缺失节点
- 按需下载并接入 Flux 等模型到现有工作流
- 诊断渲染慢或失败的原因

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: # Talk to ComfyUI in plain English.
> L5: Comfy Cozy edits your workflow, runs it on your own GPU, and lets you undo every change.
> L40: |**Claude Code or Claude Desktop**|Add the block below to your MCP config. Claude drives all 134 tools from there|

## 星数曲线

```mermaid
xychart-beta
    title "JosephOIbrahim/Comfy-Cozy 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-28", "2027-01-01"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-03 23 → 2027-01-01 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4a5501c57c8b` · [字段定义](../../DATASET.md)*
