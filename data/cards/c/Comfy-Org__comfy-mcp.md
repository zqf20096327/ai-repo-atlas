# Comfy-Org/comfy-mcp

⭐ 407 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**本地 MCP 服务器：让 AI agent 驱动你自托管的 ComfyUI**

基于 comfy-cli 构建的 stdio MCP 服务器，在用户本机作为 AI 客户端的子进程运行，通过 shell 调用 `comfy --where local` 命令驱动本地 ComfyUI。提供 43 个工具，覆盖工作流生成、异步任务监控与取消、媒体预览、节点/模型/模板内省、工作流验证与变体派生、ComfyUI 服务启停与日志管理。另有 partner_generate 流程在合作方基础设施上运行托管模型（Flux/Ideogram/Kling）。当前为 beta 状态，配套 Comfy Cloud MCP 作为远程 HTTP 版本。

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

- 43 个 MCP 工具，全部通过 comfy-cli 与本地 ComfyUI 交互
- 内省实际安装的节点、模型与模板（含自定义节点）
- 视频转 contact sheet、音频转波形供 agent 检查
- 支持 Claude Code、Claude Desktop、Cursor 等 MCP 客户端配置

## 适用场景

- 让 Claude Code 等客户端直接运行本地 ComfyUI 工作流并取回图片
- 通过对话从模板生成文生图结果
- 批量监控与取消 ComfyUI 异步任务
- 在 agent 中检查与管理本地 ComfyUI 安装

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 342 --> 411
    line [347, 355, 357, 359, 362, 366, 367, 372, 375, 377, 378, 382, 383, 384, 385, 387, 389, 391, 392, 396, 399, 402, 401, 404, 406, 406]
```

2026-11-17 347 → 2026-12-16 406（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `439ebac668c2` · [字段定义](../../DATASET.md)*
