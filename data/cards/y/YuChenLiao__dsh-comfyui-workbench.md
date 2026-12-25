# YuChenLiao/dsh-comfyui-workbench

⭐ 84 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**MCP 服务器与工作台：让 AI Agent 直接驱动 ComfyUI**

为 ComfyUI 提供 MCP 服务器与可视化工作台：从任意 JSON/PNG 工作流自动推断输入输出 schema，支持参数批量扫描、进度与 latent 预览、素材库与标签库管理，并可在本地 GPU 与云端后端（Comfy Cloud / RunningHub / 自定义代理）间热切换。提供三种接入方式：独立的 MCP 服务器（15 个工具，适配 Cursor/Codex/VS Code 等客户端）、DSH 插件（6 个可视化面板）、以及纯 Node Core SDK 嵌入自有 Agent。要求 Node >= 20；素材库仅含元数据，图片按需代理缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 API/UI JSON 或工作流 PNG 自动推断 typed schema（prompts、模型、尺寸、图像/遮罩槽位）
- comfyui_run_batch 参数网格扫描，按工作流分组避免重载基础模型，带逐项故障隔离
- 本地与多云端后端（Comfy Cloud / RunningHub / 自定义代理）共享配置热切换
- MCP 工具集 profile（full/core/lite）压缩静态 schema 开销

## 适用场景

- 让 Cursor/Codex 等 IDE 中的 AI Agent 直接运行与迭代 ComfyUI 工作流
- 无 GPU 环境下通过云端后端执行 ComfyUI 生成任务
- 管理个人素材库、Danbooru 标签库并进行批量参数扫描出图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Let any AI Agent (**Cursor / Codex / VS Code / Antigravity / DSH**) drive **ComfyUI** directly — with **automatic w
> L22: Works standalone with zero DSH dependency via **comfyui-workbench-mcp** (15 standard MCP tools, `notifications/prog
> L49: Embed workflow IO inference, resilient run/abort/timeout state management, material search, and unified `WorkbenchD

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 49 --> 87
    line [52, 54, 55, 57, 59, 62, 63, 65, 68, 70, 71, 73, 74, 77, 78, 80, 81, 82, 84, 84]
```

2026-11-26 52 → 2026-12-25 84（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `89e28152700c` · [字段定义](../../DATASET.md)*
