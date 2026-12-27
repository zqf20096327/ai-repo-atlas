# xinvxueyuan/NovelAI-Image-MCP

⭐ 16 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/xinvxueyuan/NovelAI-Image-MCP) · [官网](https://xinvxueyuan.github.io/NovelAI-Image-MCP/) · 个人维护

**把 NovelAI 图像生成接入 AI agent 的 MCP 服务器**

基于 FastMCP 4 的 MCP 服务器，将 NovelAI 图像生成 API 暴露给 Claude Desktop、Cline 等 MCP host；同时提供 typer CLI 与三个 skills.sh 技能包。覆盖 txt2img/img2img/inpaint、4× upscale、Director 工具、ControlNet 标注、tag 建议与账号订阅查询，共 11 个 MCP 工具。支持 stdio 与 HTTP 两种传输，默认启用按路由输出目录与 JSONL 审计日志；图像生成需要 NovelAI 账号的 API token，消耗 Anlas。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 MCP 工具覆盖 NovelAI 图像 API（txt2img/img2img/inpaint/upscale/Director/ControlNet 标注等）
- stdio + HTTP 双传输，HTTP 可选 bearer token 鉴权
- 默认启用路由输出目录与 append-only JSONL 审计日志，凭据不落盘
- 双返回：base64 图像块给 agent 查看，同时保存 PNG 到磁盘

## 适用场景

- 让 Claude Desktop / Cline 等 agent 对话式生成与编辑图像
- 在 shell 脚本或 CI 中用 CLI 批量生成图片
- 为 agent 安装技能包以自动选择 CLI/MCP 工具调用方式

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L20: An [MCP (Model Context Protocol)][mcp] server that exposes **NovelAI image
> L25: Built on FastMCP 4 (the fastmcp framework over the MCP SDK v2 `mcp>=2.3.0`),
> L57: - **11 MCP tools** covering the full NovelAI image API surface.

## 星数曲线

```mermaid
xychart-beta
    title "xinvxueyuan/NovelAI-Image-MCP 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-27"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-11-28 13 → 2026-12-27 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ef2675756b77` · [字段定义](../../DATASET.md)*
