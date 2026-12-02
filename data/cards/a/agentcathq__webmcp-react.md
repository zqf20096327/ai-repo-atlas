# agentcathq/webmcp-react

⭐ 92 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/agentcathq/webmcp-react) · 组织维护

**把 React 应用功能暴露为 WebMCP 工具的 hooks 库**

提供 React hooks（WebMCPProvider/useMcpTool），在 document.modelContext 上注册带类型输入的工具，供 WebMCP 兼容的 AI agent 发现并调用。Zod 定义输入可获得完整类型推断，也支持直接传 JSON Schema；原生 API 缺失时安装内置 polyfill；支持 SSR（Next.js/Remix）、React StrictMode 防重复注册、执行状态与取消（AbortSignal）、动态注册/注销及回调。需 React 18+ 与 Zod 3.25+（或 JSON Schema）。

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

- Zod-first 输入定义与类型推断，兼容 JSON Schema
- 内置 polyfill 在无原生 WebMCP 的浏览器运行
- SSR 与 StrictMode 安全，工具随组件挂载/卸载自动注册注销
- 工具执行响应式状态、AbortSignal 取消与 annotations 元数据

## 适用场景

- 让 AI agent 直接调用网页应用内的功能（如下单、查询、翻译）
- 为 Next.js/Remix 应用添加可被 MCP 客户端发现的工具
- 通过 Wordle 演示与 DevPanel 调试工具注册状态

## 场景标签

 · 领域:AI 生态/Web 前端开发

## 证据(README 行号)

> L3: React hooks for exposing typed tools on `document.modelContext`, aligned with the current WebMCP specification.
> L65: WebMCP is a proposed web standard from the W3C Web Machine Learning Community Group. It adds `document.modelContext
> L67: This library provides the React bindings for that API. `<WebMCPProvider>` installs a polyfill when native support i

## 星数曲线

```mermaid
xychart-beta
    title "agentcathq/webmcp-react 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 90 --> 93
    line [92, 91, 92, 92]
```

2026-10-30 92 → 2026-12-02 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3215d64169dc` · [字段定义](../../DATASET.md)*
