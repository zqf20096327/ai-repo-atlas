# mcpland/webpage-mcp

⭐ 30 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/mcpland/webpage-mcp) · 组织维护

**把已有网页变成 MCP 服务器，供 AI 客户端控制浏览器**

由 Chrome 扩展与 MCP Server 组成的桥接工具：扩展通过 Chrome 扩展 API 暴露浏览器能力（导航、截图、点击、读取内容、抓取网络流量、执行 JavaScript 等 20+ 工具），MCP Server 经 Chrome Native Messaging 在 AI 客户端与扩展之间转发。默认本地 stdio 传输，可选 Streamable HTTP 网关；支持跨标签上下文、工作流录制回放、语义搜索（本地向量索引）与页面可视化编辑。无托管中继，需用户自行授权扩展权限。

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

- 复用用户已打开的 Chrome（配置、登录态、Cookie、扩展）
- 20+ MCP 浏览器工具：截图、网络监控、书签、历史等
- 工作流录制/发布/触发/回放，可暴露为 MCP 工具
- 内置本地向量数据库的标签页语义搜索（SIMD WebAssembly）

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端操作我的真实浏览器会话
- 录制浏览器操作流程并在需要时自动回放
- 在多个标签页间做语义搜索与内容检索
- 在页面上做可视化编辑并生成代码 payload

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  Let AI assistants like Claude, Cursor, Windsurf, Codex, and other MCP-compatible clients control your webpage — na
> L24: The **Webpage MCP Connector** (Chrome extension) exposes real browser capabilities as MCP tools. The **MCP Server**

## 星数曲线

```mermaid
xychart-beta
    title "mcpland/webpage-mcp 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-06", "2026-12-16", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [29, 30, 29, 30, 30]
```

2026-11-27 29 → 2026-12-26 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f752d89f576c` · [字段定义](../../DATASET.md)*
