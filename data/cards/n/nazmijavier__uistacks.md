# nazmijavier/uistacks

⭐ 125 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nazmijavier/uistacks) · [官网](https://uistacks.dev) · 组织维护

**为 AI agent 界面提供动画 React 组件的 MIT 免费组件库**

面向 AI 聊天、agent 流程、仪表盘与结账等界面的动画 React 组件库，TypeScript 编写，基于 Tailwind CSS 4 与 Motion，支持 Light/Dark 主题、键盘操作与屏幕阅读器标签，并遵循 reduced-motion 降级。本仓库含 73 个 MIT 许可免费组件（每个一个 .tsx 文件），可通过复制文件、shadcn CLI 或编码 agent 安装；组件页提供 props 表与 agent 提示词。另设 Pro 版（473 组件、176 blocks、21 个应用模板），需许可密钥且代码不在本仓库。要求 React 19.2+。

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

- 73 个免费组件（MIT 许可），每个组件一个 .tsx 文件
- 提供 shadcn registry、MCP 服务器与 agent skill 三种供 agent 查找和安装组件的途径
- 样式令牌集中在 styles/tokens.css 的 CSS 变量中，组件源码进入用户仓库可编辑
- 全组件带 Motion 动画并在 reduced-motion 时降级为静态版本

## 适用场景

- 为 AI 聊天与 agent 运行界面搭建动画组件
- 让编码 agent（Claude Code/Cursor 等）通过 MCP 或 skill 按名检索并安装组件
- 构建需要 Light/Dark 与无障碍支持的仪表盘和表单界面

## 场景标签

 · 领域:前端/UI 组件库

## 证据(README 行号)

> L32: **UI Stacks components for AI agents.** Animated React components for the screens people build most: AI chat and ag
> L38: - **Built to be used by agents.** Each component page has a prompt you can paste into Claude Code, Cursor, Codex or
> L123: The components need **React 19.2 or later**, **Tailwind CSS 4** and the packages imported by each file.

## 星数曲线

```mermaid
xychart-beta
    title "nazmijavier/uistacks 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 0 --> 137
    line [3, 4, 25, 44, 48, 51, 55, 60, 71, 83, 86, 91, 99, 105, 109, 112, 115, 121, 122, 125, 125]
```

2026-11-24 3 → 2026-12-23 125（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2178ba3b0d51` · [字段定义](../../DATASET.md)*
