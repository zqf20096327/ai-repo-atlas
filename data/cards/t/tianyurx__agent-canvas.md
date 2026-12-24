# tianyurx/agent-canvas

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tianyurx/agent-canvas) · [官网](https://canvas.playrill.app/) · 组织维护 · 中文 README

**在一张画布上跟踪与编排多个 coding agent 的桌面工具**

基于 Tauri 与 React Flow 构建的桌面应用（macOS/Windows/Ubuntu），用于在同一画布上跟踪 Claude Code、Codex 等 coding agent 的会话：映射最近对话与子任务、查看等待依赖与文件产出、在 agent 间移交任务、按角色选择模型、保存团队模板并支持定时运行。支持 Conductor 工作区映射（仅 Mac）与 35 个 agent 启动配置，连接方式包括 MCP 与插件，提供 10 个在线模板与七步演示流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨工作区映射 agent 会话与子任务依赖，追踪等待关系
- 在 Codex 与 Claude Code 之间移交、委派与分支任务
- 保存团队模板并支持按日程运行（暂停/恢复/重试）
- 支持 Conductor 工作区映射（仅 macOS）与 35 个启动配置

## 适用场景

- 同时使用多个 coding agent 时查看谁在等待谁
- 把一个 agent 的产出任务移交给另一个 agent 接手
- 保存一套可复用的多角色 agent 团队模板并定时运行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Build your AI team once. Reuse it everywhere.** Map recent chats, see who’s waiting on whom and pair Codex with Cl
> L33: Compare three team diagrams in chat, with text arrows where needed. With a workflow-aware MCP, your chat draws thre
> L111: **12 features** · Change the goal or switch models as your work evolves. Keep the roles, handoffs and checks that 

## 星数曲线

```mermaid
xychart-beta
    title "tianyurx/agent-canvas 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `150a99c6ef57` · [字段定义](../../DATASET.md)*
