# patchorbit/domscribe

⭐ 200 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/patchorbit/domscribe) · [官网](https://domscribe.com) · 个人维护

**让编码代理看见运行中前端并按元素修改代码的桥接工具**

面向前端开发的双向桥接工具：构建时经 AST 注入稳定的 data-ds 元素 ID，生成 JSONL 映射清单。编码代理通过 MCP 按源码行查询浏览器实时 DOM 快照、props 与状态；用户在浏览器 overlay 点击元素并以自然语言提交修改请求，代理认领注释后定位到具体文件与行实现更改。支持 React/Vue/Next.js/Nuxt，适配 Vite/Webpack/Turbopack，生产构建剥离全部插桩，注释以 JSON 存于仓库。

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

- Code→UI：代理按源码位置查询运行时 DOM 快照与 props/state
- UI→Code：浏览器 overlay 点击元素提交修改注释，代理实时响应
- 经 MCP 暴露 12 个工具与 4 个提示，任意 MCP 客户端可接入
- 提供与 Stagewise、DevInspector MCP、React Grab、Frontman 的逐项对比表

## 适用场景

- 让 Claude Code/Copilot 等代理依据真实浏览器状态修改前端代码
- 点击页面元素直接向代理下达 UI 修改指令
- 核对某行源码在浏览器中的实际渲染效果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L32: Domscribe bridges both directions: click a DOM element to tell your agent what to change, or let your agent query a
> L184: Domscribe exposes 12 tools and 4 prompts via MCP. Agent plugins bundle the MCP config and a skill file that teache
> L244: |Feature|Domscribe|Stagewise|DevInspector MCP|React Grab|Frontman|

## 星数曲线

```mermaid
xychart-beta
    title "patchorbit/domscribe 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-22"]
    y-axis "stars" 194 --> 201
    line [195, 196, 198, 199, 200, 200]
```

2026-11-23 195 → 2026-12-22 200（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3421c508e5ee` · [字段定义](../../DATASET.md)*
