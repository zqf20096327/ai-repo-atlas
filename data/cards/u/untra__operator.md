# untra/operator

⭐ 44 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/untra/operator) · [官网](http://operator.untra.io/) · 个人维护

**给用 AI 编码工具的开发者做多 agent 工单编排的 TUI 应用**

一个 TUI 编排应用，通过 tmux/cmux/Zellij 会话包装器在多项目工作区管理多个 LLM 编码 agent，以看板工单（自有、Jira、Linear、GitHub Projects）驱动任务分配。按优先级（INV/FIX/FEAT/SPIKE）处理工单队列，支持启动、监控、暂停/恢复 agent，提供实时仪表盘与通知。通过 JSON 配置接入 Claude、Codex、Gemini CLI、Grok 等 CLI 工具，可声明 ollama、lmstudio、vllm 等 OpenAI 兼容模型服务器。安装为平台二进制或源码构建，另有 VS Code 扩展与 Web 管理组件。项目处于 ALPHA 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于看板工单的 agent 队列与优先级调度（INV/FIX/FEAT/SPIKE）
- 通过 tmux/cmux/Zellij 会话包装多项目工作区的编码 agent
- 以 JSON 工具配置接入 claude/codex/gemini/grok CLI，支持新工具扩展
- 可声明 ollama/lmstudio/vllm 等 OpenAI 兼容模型服务器并跨机器使用

## 适用场景

- 把 Jira/Linear/GitHub Projects 工单自动分配给 AI 编码 agent 执行
- 在同一工作区并行管理多个代码仓库的 LLM agent 任务
- 用本地 Ollama 或局域网 LM Studio 服务器为 agent 提供模型

## 场景标签

`多智能体` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L28: An orchestration tool for **AI-assisted** _kanban-shaped_ git-versioned software development.
> L45: `operator` is a TUI (terminal user interface) application that uses session wrappers (tmux, cmux, or Zellij) to man
> L204: - **`llm_tools`** are the agentic coding-agent CLIs (claude/codex/gemini). They're detected on PATH and drive the 

## 星数曲线

```mermaid
xychart-beta
    title "untra/operator 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-02"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 44]
```

2026-10-30 41 → 2026-12-02 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a9c8f9f5abd7` · [字段定义](../../DATASET.md)*
