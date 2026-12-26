# patchorbit/domscribe

⭐ 200 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/patchorbit/domscribe) · [官网](https://domscribe.com) · 组织维护

**前端开发者的 DOM↔源码桥接工具：让编码 Agent 看见运行中的页面**

Domscribe 通过构建期在源码中注入稳定的 data-ds ID，建立 DOM 元素与源码位置的确定性映射；开发者点击浏览器中的元素并附自然语言描述生成标注，编码 Agent 通过 MCP 获取源码位置与运行时上下文（props、state、DOM 快照）后实施修改。支持 React 18-19、Vue 3、Next.js 15-16、Nuxt 3+，配合 Vite、Webpack、Turbopack；本地 Fastify 中继经 REST/WebSocket/MCP stdio 连接浏览器与 Agent。生产构建中移除全部插桩，带匿名遥测且可关闭。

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

- 构建期 AST 注入的稳定 data-ds ID，HMR/快速刷新下不变
- Agent 可反向按源码行号查询实时 DOM、props 与组件状态
- 12 个 MCP 工具 + 4 个 prompt，任意 MCP 客户端可接入
- 提供 Claude Code、Copilot、Gemini CLI、Kiro、Cursor 插件安装方式

## 适用场景

- 点击页面元素后让 AI Agent 精确修改对应源码
- 让编码 Agent 在改样式前查询元素的真实 CSS 类名
- 多框架前端项目中做 DOM 元素到源码的定位

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L32: Domscribe bridges both directions: click a DOM element to tell your agent what to change, or let your agent query a
> L195: Domscribe exposes 12 tools and 4 prompts via MCP. Agent plugins bundle the MCP config and a skill file that teache
> L251: **4. Agent.** Your coding agent connects via MCP to **query by source** (see what any line looks like live) or **p

## 星数曲线

```mermaid
xychart-beta
    title "patchorbit/domscribe 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-26"]
    y-axis "stars" 194 --> 201
    line [195, 196, 198, 199, 200, 200]
```

2026-11-27 195 → 2026-12-26 200（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `367b1571ea3c` · [字段定义](../../DATASET.md)*
