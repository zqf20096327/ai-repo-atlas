# ds-spec/detent-ui

⭐ 148 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ds-spec/detent-ui) · [官网](https://detentui.com) · 个人维护

**为 AI 产品提供 React 界面组件、区块与模板的源码库**

Detent UI 是面向 AI 产品与 SaaS 应用的 React 组件库，覆盖 prompt 输入框、模型选择器、语音便签、agent diff 审查、运行瀑布图、预测图表以及 agent 仪表盘、支持收件箱、评测、代码审查等整屏区块和完整模板。组件通过 shadcn CLI 安装，TypeScript 源码落入用户项目并读取其主题令牌。22 个组件与 5 个区块按 MIT 许可免费，其余通过付费的 Detent Pro 提供。另提供 MCP 服务器、llms.txt 与 markdown 页面供编程 agent 检索目录与安装命令。要求 React 19 与 Tailwind CSS v4。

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

- 22 个免费组件与 5 个免费区块以 MIT 许可发布，Pro 补足其余
- 通过 shadcn CLI 安装，源码进入用户仓库并读取 shadcn 主题令牌
- 提供远程 MCP 服务器与 llms.txt，供 Cursor、Claude Code 等编程 agent 检索与安装
- 组件含动效并在 prefers-reduced-motion 下降级

## 适用场景

- 为 AI agent 应用搭建对话、审批与运行监控界面
- 为 AI 产品做 diff 审查与模型选择等交互组件
- 为 LLM 应用做带置信区间的预测图表与指标卡
- 让编程 agent 通过 MCP 检索并安装组件

## 场景标签

 · 领域:前端组件库/AI 应用开发

## 证据(README 行号)

> L5:  React components, blocks and templates for AI products.
> L37: Everything installs with the shadcn CLI. The TypeScript source lands in your project, takes your theme, and is your
> L121: - **Readable by coding agents.** An MCP server, `llms.txt` and a markdown copy of every page tell Cursor, Claude C

## 星数曲线

```mermaid
xychart-beta
    title "ds-spec/detent-ui 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 124 --> 150
    line [126, 130, 139, 142, 145, 146, 147, 148]
```

2026-12-05 126 → 2026-12-17 148（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `86789743278b` · [字段定义](../../DATASET.md)*
