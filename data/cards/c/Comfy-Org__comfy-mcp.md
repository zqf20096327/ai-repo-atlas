# Comfy-Org/comfy-mcp

⭐ 410 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**让 AI agent 通过 MCP 驱动本地 ComfyUI 的服务器**

基于 comfy-cli 构建的本地 MCP 服务器（stdio 模式），以客户端子进程方式运行，封装 44 个工具供 Claude Code、Claude Desktop、Cursor 等 MCP 客户端调用：运行工作流 JSON 或文本提示生成图像、提交/监控/取消异步任务、预览视频与音频、检索本机实际安装的节点/模型/模板、校验与编辑工作流、启动/停止/重启 ComfyUI 服务器。每个工具通过 `comfy --where local --json` 调用 comfy-cli。要求本机已安装 ComfyUI 与 comfy-cli；beta 状态。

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

- 44 个 MCP 工具覆盖生成、任务监控、媒体预览、工作流构建与 ComfyUI 管理
- 运行时检索本机实际安装的节点、模型与模板（含自定义节点）
- 每次调用 shell 到 comfy-cli `--where local`，默认指向 127.0.0.1:8188
- partner_generate 可在合作方基础设施上运行托管模型

## 适用场景

- 让 Claude Code 或 Cursor agent 直接运行本地 ComfyUI 工作流生成图片
- 对话式提交异步生成任务并收集输出文件
- 让 agent 搜索模板并生成可运行的工作流 JSON

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's
> L56: > **Status:** beta. 44 tools; core loop validated end-to-end against a live local ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 352 --> 415
    line [357, 359, 362, 366, 367, 372, 375, 377, 378, 382, 383, 384, 385, 387, 389, 391, 392, 396, 399, 402, 401, 404, 406, 407, 410]
```

2026-11-19 357 → 2026-12-18 410（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c16b54d7148` · [字段定义](../../DATASET.md)*
