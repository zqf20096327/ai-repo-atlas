# YuChenLiao/dsh-comfyui-workbench

⭐ 84 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 驱动 ComfyUI 的工作台**

面向 AI Agent 的 ComfyUI 工作台：提供独立 MCP Server（15 个工具）、DSH 可视化插件（6 个面板）与纯 Node Core SDK 三种接入方式。核心机制包括从任意 JSON/PNG 工作流自动推断类型化 schema（提示词、模型、尺寸、图像/掩码槽位）、网格参数批量扫描、latent 实时预览、输出 sidecar 元数据溯源与一键重跑变体，以及本地 GPU 与 Comfy Cloud/RunningHub 云后端的热切换。要求 Node >= 20，本地 ComfyUI 自动发现并懒启动。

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

- 任意 ComfyUI API/UI JSON 或内嵌工作流 PNG 自动推断输入输出 schema
- 15 个标准 MCP 工具，含 progress 通知与 AbortSignal 取消
- 本地 ComfyUI 与 Comfy Cloud/RunningHub 云后端免重启热切换
- DSH 插件提供资产画廊、工作流管理、素材中心等 6 个可视面板

## 适用场景

- 在 Cursor/VS Code 等编辑器里让 Agent 直接运行和迭代 ComfyUI 工作流
- 无本地 GPU 时通过 Comfy Cloud 或 RunningHub 云后端生成图像
- 对同一工作流做批量参数扫描并保留可溯源的输出元数据

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Let any AI Agent (**Cursor / Codex / VS Code / Antigravity / DSH**) drive **ComfyUI** directly — with **automatic w
> L22: Works standalone with zero DSH dependency via **comfyui-workbench-mcp** (15 standard MCP tools, `notifications/prog

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 45 --> 87
    line [48, 52, 54, 55, 57, 59, 62, 63, 65, 68, 70, 71, 73, 74, 77, 78, 80, 81, 82, 84]
```

2026-11-25 48 → 2026-12-24 84（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b7e0ea639a7` · [字段定义](../../DATASET.md)*
