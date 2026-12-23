# ochreui/ochre

⭐ 5 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ochreui/ochre) · [官网](https://ochreui.dev) · 组织维护

**面向 AI 产品的 Angular 组件库：单文件复制、零依赖**

为 AI 产品界面设计的 Angular 组件集，涵盖 Agent 运行状态、工具调用卡片、聊天、输入控件、菜单与动效，共 75 个免费组件；每个组件为单个可读文件，通过 npx CLI 复制进应用，用户持有并修改代码。基于 Angular 22+ 的 standalone、signals、zoneless 与 SSR，仅依赖 @angular/*，无 Tailwind/CDK。提供设计令牌主题系统、键盘与 ARIA 无障碍支持，并附 MCP 服务器与 agent skill 供编码代理检索和安装组件。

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

- 每个组件为单文件复制进应用，代码归用户所有
- 零依赖：仅导入 @angular/*，signals 与 zoneless、SSR 就绪
- 含 AI/聊天专用组件：Thinking Loader、Tool Call Card、Decision Inbox 等
- 提供 MCP 服务器与 agent skill，供 Claude Code/Cursor 等检索与安装组件

## 适用场景

- 为 AI 聊天或 Agent 应用搭建 Angular 界面
- 在 Angular 项目中按需复制并自定义单个 UI 组件
- 让编码代理通过 MCP 自动查找并添加组件

## 场景标签

 · 领域:前端组件库/AI 产品 UI

## 证据(README 行号)

> L7:  Angular components for AI products.
> L56: |**Built for AI products**|Thinking states, tool calls, decision inboxes, message actions and progress, next to the
> L65: Connect the Ochre MCP server and Claude Code, Cursor, VS Code or Codex can search the library, read a component's f

## 星数曲线

```mermaid
xychart-beta
    title "ochreui/ochre 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-10 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3deb7ccbbfee` · [字段定义](../../DATASET.md)*
