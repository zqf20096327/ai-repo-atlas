# Comfy-Org/comfy-mcp

⭐ 468 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Comfy-Org/comfy-mcp) · 组织维护

**本地 MCP 服务器：让 AI agent 通过 comfy-cli 驱动你自己的 ComfyUI**

基于 comfy-cli 构建的 stdio MCP 服务器，在用户本机以子进程运行，默认对接 127.0.0.1:8188 上的 ComfyUI。提供 44 个工具，覆盖工作流 JSON 执行、异步任务监控与取消、输出文件收集、节点/模型/模板内省、工作流校验与模板变体生成，以及 ComfyUI 服务器的启停与日志管理。每个工具调用 comfy 命令并解析 envelope/1 输出，comfy-cli 是执行引擎但非声明的 pip 依赖，运行时按 PATH 或 COMFY_BIN 解析。支持 Claude Code、Claude Desktop、Cursor 等客户端配置，也可切换为 Streamable HTTP 服务。状态为 beta。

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

- 44 个工具：工作流运行、任务监控、输出收集、节点/模型/模板内省
- 基于 comfy-cli envelope/1 输出，默认指向本机 ComfyUI（127.0.0.1:8188）
- 支持 stdio 与 Streamable HTTP 两种服务方式
- partner_generate 可在合作方基础设施上运行托管模型

## 适用场景

- 让 Claude Code 或 Cursor 里的 agent 直接运行本机 ComfyUI 工作流生图
- 用自然语言让 agent 搜索模板、生成工作流并执行
- 通过 agent 管理 ComfyUI 服务器的启停、日志与输入资产

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Drive your own ComfyUI from Claude Code, Claude Desktop, Cursor, or any MCP-speaking AI agent — an MCP server buil
> L33: Each tool shells out to the `comfy` command with `--where local --json`, parses comfy-cli's
> L53: cross-session cloud batches. Every tool here shells out to `comfy --where local`. Pick by where you

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-mcp 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 378 --> 471
    line [385, 387, 389, 391, 392, 396, 399, 402, 401, 404, 406, 407, 410, 412, 417, 420, 424, 427, 429, 438, 439, 447, 455, 462, 464, 464]
```

2026-12-03 385 → 2027-01-02 464（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `68f6a46ac900` · [字段定义](../../DATASET.md)*
