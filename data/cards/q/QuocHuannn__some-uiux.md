# QuocHuannn/some-uiux

⭐ 5 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/QuocHuannn/some-uiux) · [官网](https://someuiux.ventrarocket.vn) · 个人维护

**面向 AI 产品的开源 React UI 组件套件，经 shadcn CLI 复制到项目**

为 AI 产品界面提供的 MIT 开源 UI 套件，包含 645 个文档化条目（174 组件、407 区块、49 模板、15 流程），覆盖聊天、agent 运行与轨迹、工具调用、审批队列、评测、模型网关等界面，其中 AI/agent 区块 194 个。以 shadcn registry 形式分发，CLI 将源码复制进用户仓库，非依赖包；读取 shadcn/ui 主题 token，支持亮暗色、键盘与读屏、减少动效。适配器页给出从 AI SDK、Claude Agent SDK、OpenAI Agents SDK 事件流喂入 run store 的模式；要求 React 19 + Tailwind CSS v4 + shadcn/ui 项目。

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

- 645 个文档化条目（715 个 registry 条目），含 194 个 AI/agent 区块
- shadcn registry 分发：CLI 复制源码入仓库，可自由修改，无依赖包升级
- 提供 Claude Code/Codex 等的 agent skills、/llms.txt Markdown 页面与 shadcn MCP server 安装
- 适配器模式支持从 AI SDK、Claude Agent SDK、OpenAI Agents SDK 接入运行事件流

## 适用场景

- 为聊天/agent 产品快速搭出计划流、工具调用卡片与审批界面
- 搭建 agent 运行轨迹、评测与模型网关的监控面板
- 在 Next.js/Vite 等 React 项目中按主题 token 定制 AI 界面组件

## 场景标签

 · 领域:前端开发/UI 组件库（面向 AI 产品）

## 证据(README 行号)

> L5:  The open-source UI kit for AI products.
> L25: - **AI and agent UI.** Chat composers, streaming answers, agent plans, run graphs and traces, tool calls, approval 
> L64: - **Built for AI products.** Feed a run store from your agent stream and show it as a graph, lanes, a plan, a water

## 星数曲线

```mermaid
xychart-beta
    title "QuocHuannn/some-uiux 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-17 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a3d89c8b67fb` · [字段定义](../../DATASET.md)*
