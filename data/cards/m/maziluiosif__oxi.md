# maziluiosif/oxi

⭐ 38 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/maziluiosif/oxi) · [官网](https://maziluiosif.github.io/oxi/) · 个人维护

**多编码 agent 统一桌面客户端：中途切换且上下文保留**

用 Rust 编写的桌面应用（egui/eframe），将 Claude Code、Codex、Cursor、GitHub Copilot 等 agent 订阅与 API、本地模型汇入同一对话，支持中途切换 agent 并携带上下文、多 agent Orchestrator 团队在隔离 git worktree 并行协作、按回合路由与配额故障转移。内置 diff 编辑器、源代码管理、/plan、/evidence 取证、/learn 规则沉淀、Whisper 本地语音输入，自动安装 llama-server 运行 GGUF 模型。MIT 许可，提供 macOS/Linux/Windows/Android 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中途切换编码 agent 且携带完整对话上下文
- Orchestrator 主导 agent 在隔离 git worktree 中调度并行 worker 并三方合并
- Router 按回合选择模型并在配额耗尽时故障转移
- 自动安装 llama-server 下载并运行 HuggingFace GGUF 模型

## 适用场景

- 在一个客户端里同时使用多个编码 agent 订阅
- 把大任务拆给多个 agent 并行改代码再统一审查
- 在本地机器上运行开源模型做私有代码助手

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Claude Code, Codex, Antigravity, Cursor, GitHub Copilot, OpenCode, and Muse Code in one workspace.
> L105:  Any provider, or all of them. Claude Code and Codex run directly on their native CLIs; Antigravity (<code>agy acp

## 星数曲线

```mermaid
xychart-beta
    title "maziluiosif/oxi 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-07", "2026-12-14", "2026-12-22"]
    y-axis "stars" 33 --> 39
    line [34, 36, 37, 38, 38]
```

2026-11-23 34 → 2026-12-22 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8633234d2485` · [字段定义](../../DATASET.md)*
