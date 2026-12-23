# Comfy-Org/comfy-mcp

⭐ 427 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**让 AI agent 通过 MCP 驱动本地 ComfyUI 的服务器**

基于 comfy-cli 构建的本地 MCP 服务器，通过 stdio 供 Claude Code、Claude Desktop、Cursor 等 MCP 客户端以子进程方式启动。提供 44 个工具：运行 workflow JSON 或文生图、异步提交/等待/取消任务并收集输出、预览视频/音频、检索本地实际安装的节点与模型、校验与变体化 workflow、启动/停止 ComfyUI 服务。每个工具调用 `comfy --where local` 命令，默认指向本机 127.0.0.1:8188 的 ComfyUI。需 Python 3.10+，状态为 beta，AGPL-3.0 或商业许可双许可。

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

- 44 个 MCP 工具覆盖生成、任务监控、媒体预览、workflow 构建与 ComfyUI 管理
- 通过 shell 调用 comfy-cli 引擎，默认驱动本机 ComfyUI（127.0.0.1:8188）
- 运行时校验 comfy 二进制版本，不将 comfy-cli 声明为包依赖
- partner_generate 可在合作方基础设施上运行托管模型（Flux/Ideogram/Kling 等）

## 适用场景

- 在 Claude Code / Cursor 里用自然语言让 agent 运行本地 ComfyUI workflow
- 让 agent 检索本机实际可用的节点、模型与模板再生成图片
- 异步提交生成任务并由 agent 跟踪、取消并收集输出文件

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's
> L56: > **Status:** beta. 44 tools; core loop validated end-to-end against a live local ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 361 --> 433
    line [367, 372, 375, 377, 378, 382, 383, 384, 385, 387, 389, 391, 392, 396, 399, 402, 401, 404, 406, 407, 410, 412, 417, 420, 424, 427]
```

2026-11-24 367 → 2026-12-23 427（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ffddaadf08e` · [字段定义](../../DATASET.md)*
