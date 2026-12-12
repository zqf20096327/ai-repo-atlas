# ggwhite/4x

⭐ 35 · Go · MIT · 推送 2026-11-09 · [GitHub](https://github.com/ggwhite/4x) · [官网](https://ggwhite.github.io/4x/) · 个人维护

**用 Go CLI 把设计/编码/评审/测试拆给隔离 AI 角色并施加确定性护栏的开发循环工具**

4X 是一个面向开发者的 agentic 开发循环 CLI：把 Design、Code、Review、Test 拆成四个隔离角色进程，仅通过 `.4x/` 目录文件协议通信，由 Go 状态机（非 LLM）决定流程走向。护栏包括范围检查、基线快照、非法阶段跳转拒绝与验证命令白名单；每个 feature 需人工 sign-off，默认轮次预算 5。支持 7 种 runner（Claude Code、Codex、Gemini CLI、Antigravity、Copilot、Cursor、OpenCode）按角色/阶段混用，提供 Live 仪表盘、成本按角色聚合、MCP server 与 Claude Code skills。macOS/Linux 用 Homebrew 安装，三平台提供预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个隔离角色（Designer/Coder/Reviewer/Tester），通过 `.4x/` 文件协议通信
- 确定性护栏由 Go 代码实现：scope 检查、基线快照、状态机、verify 白名单
- 7 种 runner 可按角色或阶段混用（`--phase-override`）
- 4x Live 多项目仪表盘（REST+SSE），有 macOS/Windows/Linux 桌面封装

## 适用场景

- 将功能开发拆为多角色流程，评审失败自动回到修订环节
- 按角色和轮次统计 AI 编码的模型成本与重试开销
- 通过 MCP 客户端调用 4x 的 CLI 工具集
- 在 issue tracker 模式下走 issue-first 的 PR/MR 流程

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: **An agentic development loop that splits Design, Code, Review and Test into isolated AI roles, held in check by det
> L24: 4x splits the loop. Each role has a focused job, limited scope and no access to the others' reasoning: the Designer
> L154: **Layer 1: CLI** handles everything deterministic: scope validation, state transitions, baseline snapshots, eviden

## 星数曲线

```mermaid
xychart-beta
    title "ggwhite/4x 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-13 35 → 2026-12-12 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a13bf670f3a1` · [字段定义](../../DATASET.md)*
