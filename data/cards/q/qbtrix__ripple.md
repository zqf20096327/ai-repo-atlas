# qbtrix/ripple

⭐ 22 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/qbtrix/ripple) · [官网](https://ripple.pocketpaw.xyz) · 个人维护

**面向自己应用的开源生成式 UI 引擎：模型写 JSON，Ripple 渲染界面**

Ripple 接收模型生成的 JSON spec，在流式传输过程中渲染为可交互界面；渲染结果保持状态、支持双向输入绑定、表达式求值与事件处理，并将 API 调用、导航、toast 等副作用回传给宿主应用。按引擎/渲染器边界拆分为 core、svelte、react、embed、mcp 五个 npm 包，core 为无框架依赖的 headless 运行时；另提供 MCP server（ripple_render 工具）在聊天中内联渲染卡片，以及供编码 agent 使用的 Ripple skill（渲染-截图-自查-修复循环）。要求宿主应用配置 Tailwind v4（embed 路径除外）。MIT 许可。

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

- 流式渲染：spec 边传输边生长 UI，先显示骨架后逐步成型
- 引擎/渲染器拆分：core 无框架依赖，支持 headless 解析与 SSR 场景
- @ripple-ui/mcp 提供 ripple_render 工具，在支持 MCP Apps 的聊天中内联渲染
- Svelte 5 渲染器含 215 个组件与可视化编辑器

## 适用场景

- 让模型输出直接变成应用里的可交互界面
- 在 Claude Desktop/Cursor 聊天里让 agent 生成内联卡片
- 服务端解析 spec、无 DOM 测试或为其他框架编写渲染器

## 场景标签

 · 领域:LLM 应用开发/前端基础设施

## 证据(README 行号)

> L3: Open-source generative UI for your own app. A model writes a small JSON spec,
> L120: |`@ripple-ui/core`|The engine: schema, expressions, state, events, motion compilation, and a headless runtime that
> L99: `@ripple-ui/mcp` is an MCP server with one tool,

## 星数曲线

```mermaid
xychart-beta
    title "qbtrix/ripple 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-22 21 → 2026-12-21 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f190915de160` · [字段定义](../../DATASET.md)*
