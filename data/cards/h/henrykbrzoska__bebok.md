# henrykbrzoska/bebok

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/henrykbrzoska/bebok) · 个人维护

**本地优先的 AI 编程 Agent 与内置 IDE（Rust 引擎 + Tauri 桌面壳）**

用 Rust 编写的本地优先 AI 编程 Agent，内置 IDE：axum/tokio 引擎通过 HTTP + SSE 提供服务，前端为 Angular 20 zoneless 客户端，另有 Tauri 2 桌面壳。核心机制包括 agent 循环与 code/ask/plan/debug/orchestrator 预设、fleet 多 agent 编排（并发上限与 watchdog）、权限引擎（allow/ask/deny 规则）、检查点快照与回滚、代码索引（BM25 全文检索，可选 tree-sitter AST）。支持 12 个内置 HTTP 提供商、任意 OpenAI/Anthropic 兼容服务器，以及把 Claude Code 等 CLI agent 作为提供商运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 编排：orchestrator 委派 fleet 子 agent，含并发限制与 watchdog 重启
- CLI agent 作为模型：Claude Code、Codex、Copilot CLI 等经权限钩子接入
- 内置 IDE：编辑器、git gutter、终端、Xdebug 调试器、前端自动验证（截图+控制台检查）
- 每次文件改动生成检查点快照，支持按会话 diff 与回滚

## 适用场景

- 在本地终端中用多 agent 编排完成编码任务
- 需要精细权限控制（只读到 YOLO 可调）的 AI 编程工作流
- 让子 agent 自动启动开发服务器并验证前端页面
- 通过 MCP 双向集成扩展 agent 工具

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Bebok is a local-first AI coding agent with a built-in IDE: one Rust engine
> L18: |Agent loop and presets|The model picks tools itself; `code` / `ask` / `plan` / `debug` / `orchestrator` presets pl
> L22: |Any model|12 built-in HTTP providers, any OpenAI- or Anthropic-compatible server, a models.dev catalog with prices

## 星数曲线

```mermaid
xychart-beta
    title "henrykbrzoska/bebok 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2027-01-01"]
    y-axis "stars" 9 --> 18
    line [10, 12, 14, 16, 17, 17]
```

2026-12-07 10 → 2027-01-01 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c1764c9e39cd` · [字段定义](../../DATASET.md)*
