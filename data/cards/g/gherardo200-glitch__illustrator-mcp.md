# gherardo200-glitch/illustrator-mcp

⭐ 10 · TypeScript · MIT · 推送 2026-10-15 · [GitHub](https://github.com/gherardo200-glitch/illustrator-mcp) · 个人维护

**MCP 服务器：让 AI 客户端自然语言操作打开的 Illustrator 文档**

一个 Node/TS 编写的 MCP 服务器，通过 ExtendScript 桥接 AI 客户端与运行中的 Adobe Illustrator：客户端发送 tool calls，服务器将每个调用转为 ExtendScript，经 AppleScript（macOS）或 COM（Windows）在 Illustrator 内执行，返回结构化 JSON。提供 29 个工具，覆盖文档、画板、图层、形状、文本、图像、变换、对齐、颜色、选择与导出，另有 run_script 可执行任意 ExtendScript。要求本机安装 Illustrator 与 Node.js 18+，支持 macOS 与 Windows，需从源码克隆并 npm 构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 29 个工具覆盖文档/图层/形状/文本/变换/导出等操作
- run_script 可执行任意 Illustrator ExtendScript
- 图像矢量化支持 VTracer 与内置 Image Trace 两种引擎
- 支持 stdio 与 Streamable HTTP 两种传输，HTTP 模式含 DNS-rebinding 防护与可选 Token 鉴权

## 适用场景

- 用自然语言让 AI 在打开的 Illustrator 文档中创建和编辑矢量图形
- 让 AI 批量查找并修改特定图层中的内容
- 把客户提供的位图 logo 矢量化为可编辑路径
- 将画板导出为指定尺寸和格式的 PNG

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: This is an MCP (Model Context Protocol) server that bridges an AI assistant and Adobe Illustrator itself, not a gene
> L42: - The AI client sends **tool calls** over MCP.
> L54: - An MCP-capable client (Claude Desktop, Claude Code, Cursor, ChatGPT desktop with MCP, …).

## 星数曲线

```mermaid
xychart-beta
    title "gherardo200-glitch/illustrator-mcp 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-15 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c8a3b74982a5` · [字段定义](../../DATASET.md)*
