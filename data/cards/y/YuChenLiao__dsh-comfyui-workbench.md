# YuChenLiao/dsh-comfyui-workbench

⭐ 81 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/YuChenLiao/dsh-comfyui-workbench) · 个人维护 · 中文 README

**让 AI Agent 驱动 ComfyUI 的 MCP 服务与工作台**

为 Claude Code、Cursor 等客户端提供 MCP server，通过 15 个标准工具让 Agent 运行、批量扫参和迭代 ComfyUI 工作流；核心机制是从 JSON/PNG 自动推断工作流的类型化 IO schema，减少暴露给 LLM 的 token 量。支持本地 GPU 与 Comfy Cloud/RunningHub 等云端后端热切换。也可作为 DSH 插件安装获得 6 个可视化面板（素材库、标签库、画廊管理等），或以纯 Node SDK 嵌入自建 Agent。Node >= 20，本地依赖 ComfyUI。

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

- 从 ComfyUI API/UI JSON 或 PNG 自动推断类型化工作流 schema
- 本地与 Comfy Cloud/RunningHub 多后端不重启热切换
- in-chat latent 预览、批量参数扫参与一键 rerun 变体
- 99,372 条双语 Danbooru 标签库与可插拔素材包（cwb-material-pack/v1）

## 适用场景

- 在 IDE 里用对话让 Agent 运行和调参 ComfyUI 工作流
- 批量扫 seed/尺寸等参数网格生成图片
- 管理素材、姿势库与工作流资产的画廊治理

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L12: Let any AI Agent (**Claude Code / Cursor / Codex / VS Code / Antigravity / DSH**) drive **ComfyUI** directly — with
> L22: Works standalone with zero DSH dependency via **comfyui-workbench-mcp** (15 standard MCP tools, `notifications/prog

## 星数曲线

```mermaid
xychart-beta
    title "YuChenLiao/dsh-comfyui-workbench 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 35 --> 85
    line [39, 48, 52, 54, 55, 57, 59, 62, 63, 65, 68, 70, 71, 73, 74, 77, 78, 80, 81]
```

2026-11-23 39 → 2026-12-22 81（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c5d2256eb3b2` · [字段定义](../../DATASET.md)*
