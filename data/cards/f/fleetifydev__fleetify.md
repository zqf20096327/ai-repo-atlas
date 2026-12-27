# fleetifydev/fleetify

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/fleetifydev/fleetify) · [官网](https://fleetify.dev) · 组织维护

**AI 编码 agent 的统一指挥台：一屏启动、调度、查看多个 CLI agent 会话**

Fleetify 是一个桌面应用（Tauri v2，Rust shell + 本地 axum 后端），把 Claude Code、Codex、OpenCode 等 CLI agent 会话集中到一个窗口：侧边栏管理会话、Fleet chat 以自然语言分发任务、并行扇出目标并回收结果，Fleet hub 汇总各会话状态与花费。每个会话可配独立 git worktree，内置浏览器、开发服务器预览、跨 agent 共享的 prompts/skills/hooks 库、插件市场、定时任务与 MCP sidecar。需要免费账号（dev 构建可跳过），Fleet 路由智能闭源，主体代码以 FSL-1.1-ALv2 源码可得许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fleet chat：一句话分发任务、@mention 会话、目标并行扇出并回收结果
- 会话可配独立 git worktree 与分支，并从应用内开 PR
- Library/Marketplace：一次编写 prompts/skills/hooks，安装到所有支持的 CLI agent
- 捆绑 MCP sidecar：agent 间互派任务并驱动 headless 浏览器

## 适用场景

- 同时运行多个编码 agent 会话并统一查看状态与花费
- 用自然语言把一个目标拆给多个并行 agent 会话执行
- 用 git worktree 隔离多个 agent 的并行代码改动
- 以一套 prompts/skills/hooks 配置所有 CLI agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10:  A command center for AI agents. Launch, steer and watch Claude Code, Codex, OpenCode and more from one screen.
> L32: Running several coding agents means juggling terminals, branches and dashboards, and routing work between them your
> L110: Fleetify is a single Tauri v2 process. Its Rust shell embeds an axum backend on 127.0.0.1 that serves the UI, a RE

## 星数曲线

```mermaid
xychart-beta
    title "fleetifydev/fleetify 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-18", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-28 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `73ab1e32402c` · [字段定义](../../DATASET.md)*
