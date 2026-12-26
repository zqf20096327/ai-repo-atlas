# Comfy-Org/comfy-mcp

⭐ 439 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**让 AI agent 通过 MCP 协议驱动本地 ComfyUI 的服务器**

基于 comfy-cli 构建的本地 MCP 服务器，提供 44 个工具，覆盖工作流执行（支持 API 格式与 UI 导出 JSON）、异步任务监控与取消、输出文件收集、视频/音频预览（联络表/波形）、对实际安装中节点与模板的检索、工作流校验与变体生成，以及 ComfyUI 服务的启动/停止/日志管理。默认以 stdio 运行，也支持 Streamable HTTP；依赖 comfy-cli 作为执行引擎，目标为本机 ComfyUI（127.0.0.1:8188）。当前为 beta，支持 Claude Code、Claude Desktop、Cursor 等客户端配置。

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

- 44 个 MCP 工具：运行工作流、监控任务、收集输出
- 检索本机实际安装的节点/模型/模板（含自定义节点）
- 每个工具经 comfy-cli 的 --where local --json 执行
- 支持 stdio 与 Streamable HTTP 两种服务方式

## 适用场景

- 让 Claude Code/Cursor 直接运行我本地的 ComfyUI 工作流
- 用自然语言从模板生成图片并自动收集输出文件
- 让 agent 查询我装了哪些节点和模板再搭工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's
> L56: > **Status:** beta. 44 tools; core loop validated end-to-end against a live local ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 371 --> 445
    line [377, 378, 382, 383, 384, 385, 387, 389, 391, 392, 396, 399, 402, 401, 404, 406, 407, 410, 412, 417, 420, 424, 427, 429, 438, 439]
```

2026-11-27 377 → 2026-12-26 439（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e5e616b543d5` · [字段定义](../../DATASET.md)*
