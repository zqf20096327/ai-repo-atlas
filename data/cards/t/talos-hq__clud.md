# talos-hq/clud

⭐ 17 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/talos-hq/clud) · [官网](https://talos-hq.github.io/clud/) · 组织维护

**在 Claude Code 之上统一运行 Claude、Codex、DeepSeek 的开发者 CLI**

Rust 编写的 CLI 工具，把 Claude、Codex、DeepSeek 等后端模型运行在 Claude Code 交互界面（harness）上，通过 --codex/--claude/--openrouter 切换后端与路由网关；提供本地 Anthropic 兼容 API 网关（clud serve）、MCP stdio server 供 Hermes Agent 发现、持久化 agent 会话（session_* 工具）与代理公告板机制；面向开发者自动化场景提供 clud do（单 issue 到合并 PR）与 clud grind（批量处理 issue 列表）。安装脚本自动装 uv 并通过 uv tool/pipx/pip 安装；Windows 需 64 位 Win10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Claude Code harness 内运行 Codex 与 DeepSeek 后端
- 本地 Anthropic 兼容 API 网关与 MCP stdio server（Hermes 可发现）
- durable session 与 agent 公告板，支持多 agent 协调
- clud do / clud grind 完成 issue 到合并 PR 的自动化流程

## 适用场景

- 用统一 CLI 在多个模型后端间切换做编码工作
- 通过 MCP 把 clud 接入 Hermes Agent 等外部 agent
- 批量处理仓库 issue 列表直至生成合并的 PR

## 场景标签

`多智能体` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **A luxury agentic experience with Claude, Codex and DeepSeek, by running them all on Claude Code.**
> L173: `clud serve --claude` or `clud serve --codex` exposes a local
> L248: The Rust version of `clud` supports Codex directly. Use `--codex` to switch

## 星数曲线

```mermaid
xychart-beta
    title "talos-hq/clud 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a69f70900318` · [字段定义](../../DATASET.md)*
