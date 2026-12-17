# YuChenLiao/dsh-comfyui-workbench

⭐ 77 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**让 AI Agent 直接驱动 ComfyUI 的 MCP server 与工作台**

提供三种接入方式：面向 Claude Code/Cursor/Codex/VS Code 等 MCP 客户端的独立 MCP server（15 个工具、进度通知与取消）、作为 DSH 插件的可视化工作台（6 个面板：素材库、工作流管理、标签库、云端配置、ComfyUI 终端等）、以及纯 Node 的核心 SDK。从 ComfyUI API/UI JSON 或 PNG 自动推断工作流输入输出模式，支持参数网格批量扫描、latent 预览、一键变体重跑，并在本地 GPU 与 Comfy Cloud/RunningHub 云后端间热切换。中文文档齐全，含 99,372 条双语 Danbooru 标签库与姿态/服装/角色素材包（仅元数据，图片按需代理）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 JSON/PNG 工作流的自动 IO 推断，检测 prompt、模型、尺寸与图像/掩码槽位
- MCP server 提供 15 个标准工具、notifications/progress 与 AbortSignal 取消
- 本地 ComfyUI 与 Comfy Cloud/RunningHub/自定义代理多后端热切换
- comfyui_run_batch 参数网格与基于 sidecar 元数据的一键 rerun 变体

## 适用场景

- 让 IDE 中的 AI 编程助手代为生成与迭代 ComfyUI 图像
- 在无 GPU 环境下通过云后端运行 ComfyUI 工作流
- 批量扫参出图并追溯每次输出的工作流与种子元数据
- 管理带双语 Danbooru 标签与姿态素材的图像生成素材库

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Let any AI Agent (**Claude Code / Cursor / Codex / VS Code / Antigravity / DSH**) drive **ComfyUI** directly — with
> L22: Works standalone with zero DSH dependency via **comfyui-workbench-mcp** (15 standard MCP tools, `notifications/prog
> L49: Embed workflow IO inference, resilient run/abort/timeout state management, material search, and unified `WorkbenchD

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 31 --> 81
    line [35, 36, 37, 38, 39, 48, 52, 54, 55, 57, 59, 62, 63, 65, 68, 70, 71, 73, 74, 77]
```

2026-11-18 35 → 2026-12-17 77（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `557924b6619d` · [字段定义](../../DATASET.md)*
