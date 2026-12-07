# Comfy-Org/comfy-mcp

⭐ 392 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**让 AI agent 通过 MCP 操作本地 ComfyUI 的服务器**

基于 comfy-cli 构建的本地 MCP 服务器（stdio），共 42 个工具，覆盖运行 workflow JSON、异步任务监控与输出收集、节点/模型/模板的内省检索、workflow 校验与变体生成、ComfyUI 服务的启停与日志管理。默认驱动用户本机 127.0.0.1:8188 的 ComfyUI，另支持 partner 托管模型（Flux/Ideogram/Kling 等）与指向远程 ComfyUI。以 pip 包分发，状态为 beta，面向使用 Claude Code、Claude Desktop、Cursor 等 MCP 客户端的 ComfyUI 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 42 个 MCP 工具：生成、任务监控、输出收集、workflow 构建与校验
- 对实时安装做内省：搜索实际存在的节点、模型与模板（含自定义节点）
- 每个工具 shell 调用 comfy --where local，comfy-cli 为执行引擎
- 支持本地与远程 ComfyUI、partner 托管模型，及 Cloud MCP 并行安装

## 适用场景

- 在 Claude Code / Cursor 里用自然语言运行本地 ComfyUI workflow
- 让 agent 搜索模板、改槽位并生成 workflow 变体
- 从 agent 侧监控异步生成任务并收集输出文件
- 通过对话启停 ComfyUI、查看日志与排障

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's
> L44: **This server vs. Comfy Cloud MCP.** Two different servers, and running both is

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 293 --> 401
    line [302, 333, 337, 338, 341, 342, 343, 344, 347, 355, 357, 359, 362, 366, 367, 372, 375, 377, 378, 382, 383, 384, 385, 387, 389, 391, 392]
```

2026-11-07 302 → 2026-12-07 392（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7acfa01ac7c9` · [字段定义](../../DATASET.md)*
